# Complete AWS Environment Restore

Related: [[OneMAC Complete AWS Environment Contingency Plan]] · Source in repo: [docs/contigency-plan_onemac/complete-aws-environment-restore.md](https://github.com/Enterprise-CMCS/macpro-mako/blob/main/docs/contigency-plan_onemac/complete-aws-environment-restore.md)

## Document Control

| Field | Value |
| --- | --- |
| Document owner | OneMAC application operations team |
| Technical owner | OneMAC engineering team |
| Approval authority | CMS/MACPro application owner and authorized change approver |
| Classification | Internal operational runbook; do not add credentials or secret values |
| Review cadence | At least annually and after material infrastructure, recovery, or retention changes |
| Source of truth | The approved GitHub repository and this runbook |
| Execution record | Approved incident or change record for each restored stage |

Record the repository revision, incident identifier, operators, approvers, start and end times, affected stages, validation evidence, and final sign-off in the incident or change record. Commands in this runbook use placeholders and must not be amended with credentials.

Architecture and workflow references:

- Root and nested-stack orchestration: `lib/stacks/parent.ts`
- Deployment configuration and protected-stage behavior: `lib/config/deployment-config.ts`
- Deployment wrapper behavior: `bin/cli/src/commands/deploy.ts`
- Data and reindex resources: `lib/stacks/data.ts`
- API, Lambda, and attachment archive resources: `lib/stacks/api.ts`
- Authentication resources: `lib/stacks/auth.ts`
- UI infrastructure: `lib/stacks/ui-infra.ts`
- Upload and attachment resources: `lib/stacks/uploads.ts`
- Email resources: `lib/stacks/email.ts`

## Purpose and Scope

This runbook restores the complete OneMAC application environment in an accessible AWS account after loss of deployed application infrastructure. It uses the intact repository as the infrastructure and application source of truth and reconnects OneMAC to surviving external systems.

The primary compute and API platform is Lambda + API Gateway. The attachment-archive ECS/Fargate worker is the only container workload. The UI is hosted with S3 + CloudFront and protected by WAF. Amplify Hosting is not used; the React application uses the Amplify JavaScript client to communicate with Cognito and API Gateway.

The procedure covers the root stack named `{project}-{stage}`, its eight nested stacks, parent-managed resources, application data recovery, security validation, end-to-end testing, communications, rollback, and operational sign-off. It does not restore BigMAC, Kafka infrastructure, IDM, the CloudTamer-managed VPC, or legacy attachment buckets. Those systems are treated as external surviving dependencies and are validated before reconnection.

No new AWS service, SaaS product, library, or security exception may be introduced through this procedure without explicit approval.

## Assumptions

1. The approved GitHub repository, required branch or release revision, and package sources remain available.
2. The target AWS account remains accessible with MACPro Application Admin credentials and the authority required for CDK deployment.
3. BigMAC, Kafka brokers and topics, connectors, IDM, legacy attachment buckets, notification integrations, the CloudTamer VPC, and account Secrets Manager entries are external surviving systems unless incident evidence establishes otherwise.
4. The VPC is not created by this application. `lib/stacks/parent.ts` performs a VPC lookup with `Vpc.fromLookup` using `vpcName`.
5. Required Secrets Manager configuration includes the CDK synthesizer configuration, the `{project}-default` secret, an optional `{project}-{stage}` override, and referenced integration secrets. Values are never copied into the incident record.
6. The SSM parameters `/<project>/<stage>/deployment-output` and `/<project>/<stage>/deployment-config` are recreated by the parent stack. The `/<project>/<stage>/legacy-attachment-bucket-map` parameter is not written by CDK and must already exist or be restored through an approved process.
7. `useSharedOpenSearch` controls whether a stage imports shared OpenSearch CloudFormation exports or creates its own domain. A stage configured to import cannot synthesize successfully until the owner stage exports exist.
8. Shared-stage S3 resources configured with `RETAIN` may survive stack loss, but retention does not prove that their objects are complete. Feature or ephemeral-stage attachment objects configured for destruction are assumed lost.
9. Kafka recovery is limited by topic retention and connector health. Data older than Kafka retention requires an approved source-system backfill, if one exists.
10. Protected stages `main`, `val`, and `production` must not be destroyed. Recovery is performed by controlled deployment and diagnosis.

## Prerequisites

Complete and document each item before deploying any stage.

### Access and approval

- [ ] Open an incident or change record and identify the incident commander, restoration lead, security representative, application owner, and communications lead.
- [ ] Obtain explicit approval for restoration and for the selected repository revision.
- [ ] Confirm MACPro Application Admin access to the target account and region.
- [ ] Confirm access to CloudFormation/CDK, SSM, Secrets Manager, CloudWatch, Lambda, API Gateway, S3, CloudFront, WAF, SNS, SQS, ECS/Fargate, Step Functions, Cognito, SES, and OpenSearch.
- [ ] Confirm access to BigMAC/Kafka operational contacts, IDM support, networking support, and attachment data owners.
- [ ] Confirm the applicable permission boundary and IAM path from approved configuration.

### Workstation and repository preparation

Use a clean checkout of the approved revision. Do not place credentials in command history, files, or logs.

```bash
direnv allow .
nvm use
./run install
bun run build
```

The Node version must match `.nvmrc` (v22). Resolve build, dependency, or authentication failures before continuing.

### External dependency checks

- [ ] Confirm the VPC named by `vpcName` exists and has the expected `Name` tag, private subnets, routing, and DNS behavior.
- [ ] Confirm the expected Kafka broker endpoints, topics, connectors, retention windows, and consumer access are available.
- [ ] Confirm IDM endpoints and approved OIDC configuration are available when IDM is enabled.
- [ ] Confirm legacy attachment buckets and the authorized cross-account access role remain available.
- [ ] Confirm the required Secrets Manager entries exist and are not pending deletion. Validate references without displaying secret values.
- [ ] Confirm `legacy-attachment-bucket-map` exists for every stage that requires legacy attachment lookup.
- [ ] Confirm approved DNS names and certificate references remain valid, if configured.
- [ ] Determine whether retained attachment and archive buckets survived and whether their object inventories are complete.
- [ ] Inventory explicitly named S3 buckets in the target account and region before deployment:
  - attachments: `{project}-{stage}-attachments-{account}` (`RETAIN` on shared stages);
  - archive: `{project}-{stage}-attachment-archives-{account}` on shared stages;
  - UI site: `{project}-{stage}-{account}`; and
  - CloudFront logs: `{project}-{stage}-cloudfront-logs-{account}`.
- [ ] Confirm that the account-level CDK bootstrap resources referenced by `cdkSynthesizerConfig` still exist, including the asset bucket, container asset ECR repository, and publishing and deployment roles. Missing bootstrap resources block Lambda and Fargate asset publication. See `docs/runbooks/cdk-asset-image-cleanup.md` only for related bootstrap ECR context; do not perform asset cleanup during restoration.

### Approval Gate 1 — Readiness

The restoration lead and security representative must approve continuation after prerequisites are recorded. Stop if the VPC, required secret configuration, permission boundary, Kafka connectivity, or stage ownership of shared OpenSearch is unresolved.

## Component Inventory

The root stack is `{project}-{stage}`. `lib/stacks/parent.ts` creates and connects the following eight nested stacks:

1. **networking** — creates the Lambda security group within the looked-up VPC.
2. **alerts** — creates the SNS alert topic and related alert infrastructure.
3. **ui-infra** — creates the UI S3 bucket, CloudFront distribution, WAF controls, and optional domain integration.
4. **uploads** — creates attachment storage and ClamAV scanning resources.
5. **data** — creates or imports OpenSearch, configures Kafka sink Lambdas, and creates the data reindex Step Functions state machine.
6. **api** — creates API Gateway, application Lambdas, the attachment-archive ECS/Fargate worker, archive queues, and archive Step Functions workflows.
7. **auth** — creates Cognito resources and configures IDM OIDC integration when enabled.
8. **email** — creates SES configuration and the `processEmails` consumer, which starts at `LATEST`.

The parent stack also manages encrypted attachment-archive SQS rebuild, retry, and dead-letter queues. These queues are expected to be empty after recreation. It publishes the SSM parameters `deployment-output` and `deployment-config`, including identifiers consumed by the UI deployment step.

Component restoration behavior:

- Lambda + API Gateway provide the primary application compute and API.
- The attachment-archive ECS/Fargate worker is the only container workload.
- S3 + CloudFront provide UI hosting; WAF protects the distribution.
- Cognito IDs, API Gateway URLs, CloudFront identifiers, and SQS queues are recreated.
- OpenSearch is created or imported according to `useSharedOpenSearch`.
- Kafka sinks restore indexed business and reference data from surviving topics.
- Attachments depend on retained buckets, legacy sources, changelog replay, and archive backfill workflows.
- Email processing resumes from new Kafka events; historical email delivery is not replayed.

## Restoration Procedure

Perform all steps in order. Use one approved operator to run commands and a second operator to review outputs and record evidence.

### 1. Declare the recovery baseline

1. Record the approved commit, stage configuration owner, AWS account alias, region, and incident identifier.
2. Freeze unrelated deployments and configuration changes for affected stages.
3. Confirm no active CloudFormation operation is running against `{project}-{stage}`.
4. Capture the known pre-loss architecture, data cutoff, Kafka retention horizon, and attachment inventory from approved records.

### 2. Validate configuration dependencies

1. Review `lib/config/deployment-config.ts` and confirm required fields are present in approved Secrets Manager configuration.
2. Confirm `vpcName`, broker configuration, permission boundary, IAM path, domain configuration, IDM configuration, integration secret references, and `useSharedOpenSearch` are correct for the target stage.
3. Validate `legacy-attachment-bucket-map` without exposing its values in logs or tickets.
4. Determine the OpenSearch path:
   - **Import path:** `useSharedOpenSearch` is true; wait for the `main` shared OpenSearch exports.
   - **Create path:** `useSharedOpenSearch` is false; the `data` stack provisions a VPC OpenSearch domain.
5. Confirm shared-stage and feature-stage topic namespace expectations before enabling consumers.
6. Validate the CDK bootstrap asset bucket, container asset ECR repository, publishing roles, and deployment roles identified by `cdkSynthesizerConfig`. Restore or reconcile missing bootstrap resources through the approved account-level CDK bootstrap process before application deployment.
7. Resolve any explicitly named S3 bucket collision before deploying the affected stage. CDK cannot automatically adopt an existing bucket:
   - If a named bucket contains required objects, preserve it and use an approved CloudFormation resource-import or reconciliation path to bring it under the restored stack.
   - If a named bucket is empty, obtain and record the data owner's approval before releasing the name through the approved account process.
   - Do not delete retained data or destroy a protected-stage application stack to release a bucket name.

### 3. Prepare the external network and integrations

1. Verify the VPC lookup succeeds against the expected VPC and private subnets.
2. Verify network paths from the private subnets to Kafka, OpenSearch, Secrets Manager, IDM, legacy attachment sources, and other required endpoints.
3. Verify the Kafka topics and connectors are stable before application consumers begin replay.
4. Verify notification and email integrations through metadata checks that do not reveal a secret.
5. Escalate to the owning team if an external surviving dependency is unavailable; do not replace it with an unapproved product.

### Approval Gate 2 — Deploy shared stages

The application owner, restoration lead, and security representative must approve shared-stage deployment after configuration and connectivity evidence is attached to the incident record.

### 4. Restore `main`

`main` must be restored first because downstream stages may import its shared OpenSearch exports and because it establishes the ephemeral archive bucket behavior required by the shared-stage sequence.

```bash
./run deploy --stage main
```

The wrapper runs CDK deployment, writes the UI environment from SSM, builds the React application, synchronizes the built UI to S3, and invalidates CloudFront as implemented in `bin/cli/src/commands/deploy.ts`.

After the command returns:

- [ ] Confirm the `{project}-main` root stack and all eight nested stacks completed successfully.
- [ ] Confirm `deployment-output` and `deployment-config` exist under the stage SSM path.
- [ ] Confirm OpenSearch endpoint and domain exports exist when `main` owns shared OpenSearch.
- [ ] Confirm the UI objects were synchronized to S3 and the CloudFront invalidation completed.
- [ ] Confirm no unexpected CloudFormation replacement or permission-boundary failure occurred.

### 5. Allow `main` reindex and replay to stabilize

On creation, `RunReindex` starts `{project}-main-data-reindex`. The workflow removes Kafka triggers, deletes indices, runs `setupIndex`, recreates triggers at `TRIM_HORIZON`, and checks consumer lag. SEATool `State_Plan` processing precedes the full CDC replay.

Do not advance while index setup is incomplete, consumers are failing, or lag is increasing without explanation. Follow the validation in **Data and State Recovery**.

### 6. Restore `val`

After `main` shared exports and data services are stable:

```bash
./run deploy --stage val
```

Confirm the root and nested stacks, SSM outputs, Cognito resources, API, UI, consumers, logging, WAF, and alerts. If `val` uses shared OpenSearch, verify that it imported the approved shared endpoint rather than creating an unintended domain.

### 7. Restore `production`

Production restoration requires a separate recorded approval after `main` and `val` validation evidence is accepted.

```bash
./run deploy --stage production
```

Confirm the same infrastructure checks as `val`. Do not begin user traffic restoration until data recovery, security validation, and end-to-end validation are complete.

### 8. Restore approved feature stages

Restore only feature stages authorized by the incident commander, and only after shared infrastructure is healthy.

```bash
./run deploy --stage <stage>
```

Stage names must contain only stage-safe lowercase letters, numbers, and hyphens. For each stage, confirm whether `useSharedOpenSearch` imports the shared domain or creates a dedicated domain. Feature-stage attachment objects formerly governed by destructive removal behavior must be treated as lost unless recovered from an external source.

### 9. Re-enable controlled access

1. For each configured custom domain, confirm the referenced ACM certificate ARN remains valid for the approved `domainName`. Update the existing DNS record to point the approved `domainName` to the new CloudFront distribution. Because `lib/stacks/ui-infra.ts` configures the certificate and CloudFront alias but does not create Route 53 records, the application must be served through the new CloudFront hostname until the DNS update is completed and validated.
2. Keep public or user access restricted until all required validation checklists pass.
3. Restore scheduled jobs, integrations, and user access in a documented sequence.
4. Monitor API errors, Lambda failures, Kafka lag, OpenSearch health, attachment queues, archive workflows, authentication errors, email processing, WAF events, and alerts.
5. Record the exact time the environment is declared available.

## Data and State Recovery

Classify each dataset before declaring restoration complete:

- **Replay:** Reconstruct from surviving Kafka events within retention.
- **Rebuild:** Recreate infrastructure identifiers or derived state from code, replay, and approved source systems.
- **Lost:** No supported in-repository recovery source exists after complete environment loss.
- **Externally surviving:** Owned outside the restored Mako deployment and validated before reconnection.

### OpenSearch and Kafka replay

1. Monitor `{project}-{stage}-data-reindex` through every state: delete triggers, delete indices, `setupIndex`, create triggers at `TRIM_HORIZON`, and `checkConsumerLag`.
2. Confirm replay for main package records, changelog records, users and roles, and SEATool types, subtypes, and CPOCs.
3. Confirm `sinkMain`, `sinkChangelog`, `sinkTypes`, `sinkSubtypes`, and `sinkCpocs` are consuming the intended topics and writing to the expected stage index namespace.
4. Verify consumer lag reaches an approved steady state and no poison event is repeatedly failing.
5. Compare record counts and sampled records against BigMAC or another approved source of truth.
6. Run the shared-stage SEATool status mismatch report and resolve unexplained differences before sign-off.

The source topic names differ by stage behavior: shared stages use global names, while development stages use the project/stage topic namespace configured by the application. Do not redirect consumers without approval.

### Cognito and authentication state

Cognito user pool, client, identity pool, and generated IDs are rebuild items. Restore them through CDK and validate approved user seeding and IDM OIDC integration. Do not assume pre-loss Cognito identifiers remain valid. Update dependent configuration only through the deployment workflow and generated `deployment-output`.

### Attachments and archives

1. Inventory the attachments bucket, retained archive bucket, legacy attachment buckets, and archive queue depth.
2. If retained objects survived, validate encryption, object count, representative checksums or metadata, access controls, malware-scan behavior, and retrieval.
3. If a `RETAIN` bucket exists but is empty or incomplete, do not classify retention alone as recovery. Record the gap and follow the rebuild path.
4. Allow `sinkChangelog` replay to enqueue archive rebuild work.
5. After OpenSearch and changelog replay stabilize, execute the existing approved historical attachment backfill Step Functions workflow for the stage.
6. Monitor the parent-managed rebuild, retry, and dead-letter SQS queues and the attachment-archive ECS/Fargate worker until the backlog is resolved or explicitly accepted.
7. On shared stages, run the existing archive integrity workflow and investigate missing, duplicate, quarantined, or inaccessible attachment objects.

Historical attachment archive recovery depends on changelog events and source buckets. Events older than Kafka retention require the existing historical backfill path and available legacy objects.

### Draft, email, and unrecoverable state

The following state is lost unless a separately approved external backup is identified:

- Drafts stored in `draftmain`, because draft changes are API-only and are not published to Kafka.
- Historical emails, because `processEmails` begins at `LATEST`.
- API writes that failed before `produceMessage` succeeded; that failure path has no application DLQ.
- Events older than Kafka retention when no source-system backfill exists.
- Ephemeral-stage attachment objects removed under destructive bucket policy.

Document the count or best estimate, affected time range, business impact, user remediation, and approval for every accepted loss. Do not represent recreated empty resources as recovered business data.

### Externally surviving state

Validate, but do not rebuild, BigMAC/Kafka, IDM, CloudTamer VPC resources, legacy attachment buckets, account Secrets Manager entries, and notification secrets. Record the external owner, validation time, and evidence reference for each dependency.

## Security and Compliance Validation

Security requirements remain unchanged during contingency restoration. No emergency exception may bypass the permission boundary, least privilege, encryption, logging, WAF, secret handling, or approval requirements without formal authorization.

### Identity and access

- [ ] Confirm every role uses the approved IAM path and permission boundary.
- [ ] Review Lambda, ECS task, Step Functions, and deployment roles for least privilege.
- [ ] Confirm Cognito and IDM authentication and authorization behavior.
- [ ] Confirm no temporary administrator credential was embedded in code, SSM, logs, or UI configuration.
- [ ] Confirm cross-account legacy attachment access is limited to the approved role and buckets.

### Data protection and secrets

- [ ] Confirm encryption at rest and in transit for S3, SQS, OpenSearch, Kafka connections, logs, and other managed data paths.
- [ ] Confirm Secrets Manager references resolve without printing secret values.
- [ ] Confirm `legacy-attachment-bucket-map` and deployment SSM parameters have expected access controls.
- [ ] Confirm retained buckets did not acquire public access or unauthorized policies.
- [ ] Confirm attachment malware scanning and quarantine behavior operate as designed.

### Network, edge, and monitoring controls

- [ ] Confirm VPC lookup selected the intended network and that security-group rules match the approved architecture.
- [ ] Confirm CloudFront uses the intended origin and WAF association.
- [ ] Confirm API Gateway, Lambda, ECS/Fargate, Step Functions, Cognito, CloudFront, WAF, and OpenSearch logging are enabled as designed.
- [ ] Confirm SNS alert delivery and relevant CloudWatch alarm behavior with an approved non-destructive test.
- [ ] Review deployment and application logs for unauthorized access, unexpected egress, policy failures, or exposed data.

### Approval Gate 3 — Security acceptance

The security representative and application owner must approve the completed checklist and any documented exception before production traffic is restored.

## End-to-End Validation

Perform validation with approved test identities and non-sensitive test records. Save timestamps, correlation identifiers, screenshots where authorized, and log references in the incident record.

### Functional workflow

- [ ] **Authentication:** Sign in through Cognito and IDM, where enabled, and confirm the expected role and session behavior.
- [ ] **UI:** Load the application through CloudFront, verify WAF permits valid traffic, and confirm static assets and navigation.
- [ ] **API:** Call representative read and write operations through API Gateway and verify Lambda responses, authorization, and logging.
- [ ] **Kafka:** Submit an approved test change, verify publication to the intended topic, and confirm consumer processing.
- [ ] **OpenSearch:** Confirm the test record and representative restored records are searchable in the correct index.
- [ ] **SEATool:** Run or review the SEATool status mismatch report and validate types, subtypes, CPOCs, and status behavior.
- [ ] **Attachment:** Upload, malware-scan, retrieve, and authorize access to a non-sensitive test attachment.
- [ ] **Archive:** Verify the attachment archive workflow, ECS/Fargate worker, retry behavior, and resulting archive object.
- [ ] **Email:** Trigger an approved test notification and verify only current events are processed.
- [ ] **Alert:** Perform an approved non-destructive alert test and confirm delivery to the expected operational channel.

### Operational validation

- [ ] All eight nested stacks are healthy and show no failed or unexpected in-progress operation.
- [ ] CloudWatch logging is current and contains no unexplained critical error.
- [ ] Kafka lag and OpenSearch health meet the approved operational threshold.
- [ ] Attachment rebuild, retry, and dead-letter queue depths are understood and accepted.
- [ ] CloudFront serves the current UI and the API endpoint in generated UI configuration is correct.
- [ ] No secret value or sensitive test data appears in deployment evidence.
- [ ] Business, operations, security, and technical owners provide sign-off.

## Communications

The communications lead maintains a single approved incident channel and status record.

1. **Activation notice:** State the incident scope, affected stages, user impact, restoration lead, communications cadence, and next update time.
2. **Readiness update:** Report prerequisite status, external surviving dependency status, known data-loss windows, and the approved deployment order.
3. **Stage updates:** Report start, completion, validation status, and blockers for `main`, `val`, and `production` separately.
4. **Risk update:** Disclose confirmed or suspected loss of drafts, emails, attachments, or events beyond retention to the application owner and records/security stakeholders.
5. **Service restoration notice:** State which functions are restored, which residual risks remain, monitoring duration, and the sign-off authorities.
6. **Closure notice:** Link the evidence package, timeline, RTO/RPO assessment, accepted losses, follow-up actions, and owner for the post-incident review.

Do not include credentials, secret values, sensitive payloads, or unrestricted infrastructure exports in communications.

## RTO/RPO

This repository does not define a numeric recovery time objective (RTO) or recovery point objective (RPO). The incident commander must obtain the applicable system authorization, continuity plan, or business owner targets and record them before execution.

RTO measurement starts when the restoration incident is declared and ends when production satisfies the success criteria and receives sign-off. Major drivers include VPC and external dependency availability, CDK deployment duration, OpenSearch creation or import, Kafka replay volume, consumer lag, UI publication, attachment historical backfill, and approval timing.

RPO is data-source-specific:

- Kafka-backed main, changelog, users/roles, and SEATool data can be replayed only within Kafka retention unless an approved upstream backfill exists.
- Draft RPO is not guaranteed after complete environment loss because drafts are not on Kafka.
- Historical email RPO is not recoverable through `processEmails`, which begins at `LATEST`.
- Attachment RPO depends on surviving retained objects, legacy source buckets, changelog retention, and historical backfill coverage.
- Infrastructure identifiers have an RPO of zero business records because they are rebuilt from code, but their values will change.

Record achieved RTO and RPO, deviations, causes, and approving authority at closure. Do not claim compliance solely because infrastructure redeployed.

## Rollback

Rollback for a failed or unsafe restoration is: **pause, diagnose, redeploy, escalate**. Protected stages must not be destroyed.

1. **Pause:** Stop advancement to the next stage, restrict user traffic if needed, and suspend replay or backfill workflows only through their approved operational controls.
2. **Diagnose:** Preserve CloudFormation events, deployment logs, application logs, consumer lag, queue depth, security findings, and the last known-good repository revision. Determine whether the cause is code, configuration, data, permissions, network, or an external dependency.
3. **Redeploy:** Correct only the approved source or configuration issue, rebuild locally, obtain approval, and rerun the stage deployment. CDK remains the infrastructure source of truth.
4. **Escalate:** Engage networking, BigMAC/Kafka, IDM, security, attachment data owners, or AWS support according to the diagnosed ownership boundary.

Do not manually delete protected-stage resources to force deployment. Do not purge Kafka topics, OpenSearch indices, retained S3 objects, Cognito users, queues, or logs as a rollback shortcut. If replay or backfill is producing incorrect state, pause the workflow, preserve evidence, and obtain data-owner approval before corrective processing.

## Success Criteria

Restoration is complete only when all applicable criteria are met:

- [ ] The approved revision deployed the `{project}-{stage}` root stack and all eight nested stacks: networking, alerts, ui-infra, uploads, data, api, auth, and email.
- [ ] Parent-managed attachment-archive SQS queues and SSM `deployment-output` and `deployment-config` parameters exist with expected controls.
- [ ] Lambda + API Gateway, the attachment-archive ECS/Fargate worker, and the S3 + CloudFront UI are operational.
- [ ] Cognito and IDM authentication, API authorization, WAF, logging, encryption, permission boundary, least privilege, alerts, and secret handling pass validation.
- [ ] OpenSearch health and Kafka replay meet approved completeness and lag thresholds.
- [ ] SEATool reference and status validation is accepted.
- [ ] Attachment upload, retrieval, archive, retained-object validation, and historical backfill status are accepted.
- [ ] Lost data and data beyond retention are quantified or bounded and approved by the business owner.
- [ ] End-to-end API, UI, Kafka, OpenSearch, email, archive, and alert tests pass.
- [ ] Operations, engineering, security, and the application owner provide recorded sign-off.
- [ ] RTO/RPO results, residual risks, monitoring period, and follow-up actions are documented.

## Residual Risks

1. **VPC existence:** CDK depends on a VPC lookup by `vpcName`; it does not create the VPC. If the external CloudTamer VPC or its `Name` tag is missing, deployment is blocked until the network owner restores the approved VPC.
2. **Configuration survivability:** Secrets Manager entries and `legacy-attachment-bucket-map` are not recreated by the Mako application stack. Missing values require restoration through an approved secret or configuration recovery process.
3. **Retained storage completeness:** A bucket configured with `RETAIN` may survive while objects are empty, incomplete, inaccessible, or inconsistent. Retention policy is not evidence of data completeness.
4. **Shared OpenSearch dependency:** `useSharedOpenSearch` determines import versus create behavior. Importing stages depend on `main` exports and cannot safely proceed if those exports or the shared domain are unavailable.
5. **Kafka retention:** Replay cannot recover events outside the available retention window without an approved source-system backfill.
6. **Irrecoverable application state:** Drafts, historical emails, writes that failed before Kafka publication, and some ephemeral attachment objects may be permanently lost.
7. **Archive convergence:** Historical attachment backfill and archive integrity processing may extend beyond application availability and require continued monitoring after service restoration.
8. **Unwired consumers:** `sinkInsights` and `sinkLegacyInsights` exist in source but are not wired to Kafka event source mappings. They are residual code only and must not be enabled as part of this restoration.
9. **Changed identifiers:** Rebuilt Cognito, API Gateway, CloudFront, and other generated identifiers can invalidate stale bookmarks, cached configuration, or external references until approved consumers refresh them.
10. **External dependency integrity:** Availability of BigMAC/Kafka, IDM, legacy buckets, the VPC, and notification services does not by itself establish data completeness or correct configuration; each owner must provide validation evidence.
11. **Named S3 bucket collisions:** Surviving attachments, archive, UI site, or CloudFront log buckets with explicit names block stack recreation until they are imported or reconciled into the restored stack, or their names are released following recorded data-owner approval.

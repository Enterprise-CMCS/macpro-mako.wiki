Storybook can be used for more than just accessibility tests. It is also a convenient way to develop new front end features in isolation without having to navigate through the application over and over.

## Running Tests

To run the tests in the Storybook UI, click on the up arrow in the Run tests panel.

<img alt="Click the up arrow in the Run tests panel" src="https://github.com/user-attachments/assets/124848e5-57d8-4a26-ad48-9fa3c3a94460" />


Make sure the checkbox next to Accessibility is checked.

<img alt="Check the Accessibility checkbox" src="https://github.com/user-attachments/assets/8ad0d134-886f-4786-8d73-adc2657158e6" />


Click the Run tests button.

<img alt="Click the Run tests button" src="https://github.com/user-attachments/assets/4d8839c8-3a30-414b-9fd4-cc1e4c988d86" />


The test results will show up in the testing panel.

<img alt="tests running" src="https://github.com/user-attachments/assets/639c4b1d-1f3a-4dd7-b865-fa1a29222d5a" />


<img alt="test results" src="https://github.com/user-attachments/assets/797ffbdb-d085-4032-9e6e-f840f7350671" />


## Handling Accessibility Errors

If there is an accessibility error, it will show up in the testing panel and the story list panel.

<img alt="accessibility error" src="https://github.com/user-attachments/assets/6e09159b-8f0b-45d7-b2bb-c3a7ac9a469a" />


Open the failing story and then click the Accessibility tab in the Add-on panel.

<img alt="accessibility panel" src="https://github.com/user-attachments/assets/bac16a70-7648-4af6-ab07-5ceae7232321" />


Click on the error to see more details. Click on the Jump to element button and the failing element will have a pulsing highlight.

<img alt="accessibility error details" src="https://github.com/user-attachments/assets/0661a23c-a719-4ff6-b136-af094168a9ef" />


This should give you the information that you need to resolve the issue. Once you save, it will re-render the story and if the issue is resolved, it will show 0 Violations in the Accessibility tab of the Add-on panel. The results in the story and testing panel won't clear until you run the tests again.

<img alt="violations resolved" src="https://github.com/user-attachments/assets/7c019375-caf8-44f9-bb62-396e4170a623" />


<img alt="after rerunning tests" src="https://github.com/user-attachments/assets/41c5900f-1292-4a35-a438-3f9547855c71" />
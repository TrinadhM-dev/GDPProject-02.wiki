# Test Plan

## MS-Applied Computer Science Chatbot Project​

## Last updated: 2/20/2024

----

### Introduction

#### The purpose of the document is to outline the testing strategy and procedures for ensuring the functionality, usability, and effectiveness of the chatbot. It functions as a project roadmap for the testing phase, outlining the goals, procedures, tools, and schedules necessary to validate the chatbot's functionality.
### Summary of Goals:

**Functional Testing**: Verify that the chatbot performs its intended functions accurately and reliably, including responding to user queries, executing commands, and providing relevant information. <br>
**Usability Testing**: Assess the user experience by evaluating the chatbot's interface, language understanding capabilities, response time, and ease of interaction.<br>
**Integration Testing**: Ensure seamless integration with existing systems, platforms, and databases, if applicable.<br>
**Performance Testing**: Measure the chatbot's performance under various loads and scenarios to identify potential bottlenecks or issues related to scalability.<br>
**Security Testing**: Validate the chatbot's security measures to safeguard user data and prevent unauthorized access or malicious activities.<br>
**Compatibility Testing**: Verify compatibility with different devices, browsers, and operating systems to ensure a consistent experience across various environments.<br>
### References

Include here (at minimum) links to:

* Project description/summary/charter
* Functional Requirements Documentation
<h4> Brief Summary </h4>
 Inefficient communication methods on our course websites result in delays and frustration among students and administrative staff. Access difficulties, lack of personalized information, and irregular updates compound the problem. Additionally, the enrollment process is complex, leading to reduced consumer happiness.

<h4> Motivation for solving the problem</h4>
 By implementing efficient communication methods through a chatbot, we can provide quicker responses to students, reduce administrative workload, and enhance overall customer satisfaction. <br> <br>

[Project Description](https://github.com/TrinadhM-dev/GDPProject-02/wiki/Project-Charter-(Iteration-1)) <br>
[Functional Requirements](https://github.com/TrinadhM-dev/GDPProject-02/wiki/Functional-Requirements-List)

#### To be tested

The data in this table is for testing an AI chatbot involves assessing various aspects of its functionality, performance, and user experience. Here are some key functionalities that typically need to be tested:

| Feature description | List of functional requirements | 
| ------------------- | ------------------------------- |
| Response Generation | FR 1.0|
| User Input Handling | FR 2.0|
| Responsiveness | |
| Response Generation | FR 3.0 |
| Intent Recognition | FR 4.0 |
| Information Retrieval | FR 5.0 |
#### Not to be tested

| Feature description | List of functional requirements | Rationale |
| ------------------- | ------------------------------- | --------- |
| Accessibility | FR 6.8 | Cannot be checked as we are not developed for physically challenged people even though we implemented and kept an eye on AX|
| Highly Customized Features| | If the chatbot includes highly customized or specialized features that are tailored to a specific client or niche market, testing may be limited to those specific functionalities rather than broader, general-purpose testing.|

### Approach

#### Tools

1. Development Environment
 * Visual Studio Code: A lightweight yet feature-rich code editor with extensive Python support through extensions where we have developed al.
* Jupyter Notebook/JupyterLab: Interactive computing environments for creating and sharing documents containing live code, equations, visualizations, and narrative text.
2. Testing:
* pytest: A popular testing framework for Python that makes it easy to write simple and scalable test cases.
* unittest: The built-in unit testing framework included with Python, providing a set of tools for constructing and running tests.
* coverage.py: A tool for measuring code coverage of Python programs, helping identify areas of code that are not adequately covered by tests.

3.Debugging:
* pdb: The Python debugger, a built-in module for interactive debugging of Python programs.
* console: The chrome debugger, used to debug the JS code using inspect the elements.

4.Documentation: <br>
**WIKI:**
 
  1.Collaboration: Wikis allow multiple contributors to create, edit, and maintain documentation collaboratively. This enables the entire project community to contribute their knowledge and expertise, resulting in more comprehensive and up-to-date documentation.

  2.Flexibility: Wikis provide a flexible platform for organizing and structuring documentation content. Contributors can easily create new pages, organize content into categories, and link related pages together, adapting the documentation structure to the project's needs.

  3.Version Control: Like other content on GitHub, wiki pages are version-controlled, allowing users to track changes, revert to previous versions, and view the history of edits. This ensures transparency and accountability in the documentation process.

  4.Accessibility: Wikis are accessible to all project members with appropriate permissions, making it easy for anyone to access, read, and contribute to the documentation. This promotes inclusivity and encourages participation from a diverse range of contributors.

  5.Integration: GitHub wikis are tightly integrated with repositories, making it easy to link wiki pages to other project resources such as README files, issues, pull requests, and code. This integration facilitates navigation and cross-referencing between documentation and codebase.

  6.Searchability: GitHub wikis include a search functionality that allows users to quickly find relevant information within the documentation. This helps users locate specific topics or articles without having to manually browse through the entire wiki.

#### Methods

* Unit testing (which tools)
 * pytest: This is a third-party testing framework that provides a simpler syntax and more features compared to unit tests. Pytest also supports fixtures for setting up and tearing down test environments and parameterized testing.
 * Jasmine for Karma:  Karma is a test runner developed by the AngularJS team. When combined with Jasmine, it provides a powerful testing environment for running tests in real browsers or headless environments, making it suitable for testing web applications. 
* Other kinds of testing

### Test Deliverables
Test deliverables collectively ensure that the chatbot AI is thoroughly tested, validated, and ready for deployment, providing confidence in its performance, reliability, and user experience.

#### Login

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| FR 1.1      | Response Generation | Unit | Hemanth kagitha | yes |
| FR 1.1     | Responsiveness of UI | UI (selenium) | Trinadh Machanavazzala | No |
| FR 2.0      | User Input Handling| Unit(pytest) | Praveen kumar|Yes |
| FR 3.0 | Response Generation| Unit(pytest)| Manasa Akula| No|
|FR 4.0 | Intent Recoginition|Unit|Teja Dasari|No|
|FR 5.0 | Information Retrieval |Unit | Mahesh Kollipara| Yes|
| FR 1.2      | UI feedback Form  | UI (selenium) | Trinadh Machanavazzala |Yes |

#### Another feature

| Requirement | Test Case Description | Test Type | Person Responsible | Completed |
| ----------- | --------------------- | --------- | ------------------ | --------- |
| | | | | |
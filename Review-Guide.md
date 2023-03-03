General Guideline:

Be considerate and respectful (assuming that everyone is intelligent and well-meaning): This guideline emphasizes the importance of maintaining a professional and respectful tone during a code review. The goal is to ensure that all parties involved feel comfortable sharing and receiving feedback, without fear of being judged or attacked personally. It's important to approach the review process with an open mind and to assume that everyone involved is intelligent and well-meaning.
Avoid long comment trails (communicate in person): It's often more efficient to communicate in person, particularly if the review feedback involves complex or nuanced issues that are difficult to convey in writing. Long comment trails can be confusing and difficult to follow, so it's important to use other communication methods like video conferencing or phone calls to ensure that everyone is on the same page.
Provide encouraging and positive feedback (encouragement and appreciation for good practices): Positive feedback is an essential part of the code review process. It helps to build trust and encourage developers to continue to produce high-quality code. It's important to provide constructive feedback that highlights the strengths of the code, as well as areas that need improvement.
Agree on a coding style (avoid prolonged discussion on cosmetic aspects and inconclusive comments about style): It's important to agree on a coding style before beginning the review process. This can prevent prolonged discussions about cosmetic aspects of the code, which can be distracting and time-consuming. Code style is important, but it's also important to avoid getting bogged down in minor details that don't impact the code's functionality.
Authors Guideline:

Ensure prerequisites are met: Before submitting a pull request (PR) for review, ensure that all the prerequisites have been met, such as tests passing and code coverage being satisfactory.
Provide context (Background, Supplementary Documentation): Providing sufficient context for the changes made in the PR can help the reviewer understand the code better. This includes supplementary documentation, relevant links, and any necessary background information.
Choose the right reviewer(s): Choosing the right reviewer(s) ensures that the code is reviewed thoroughly and accurately. Consider the reviewer's expertise and experience when selecting them.
Add observers for a PR if possible (who may benefit from it): Adding observers to the PR review process can help them gain knowledge and learn from the review process.
Choose the right number of reviewers: The right number of reviewers depends on the size and complexity of the code changes. Too many reviewers can lead to conflicts and conflicting feedback, while too few can result in insufficient review coverage.
Make small successive PRs (each one focused on a single change): Making small PRs with focused changes can make the review process more manageable and ensure that each change is thoroughly reviewed.
Create new tasks for large comments (add a link to it in the review) and complete the review: Large comments or issues can be broken down into smaller tasks to ensure that they are reviewed and resolved.
Include sufficient code comments for reviewer's understanding: Including sufficient code comments can help the reviewer understand the code and its intent better.
Answer all comments and conclude: It's important to address all comments made by the reviewer(s) and conclude the review process in a timely manner.
Reviewers Guideline:

Empathize with the author (avoid bias): It's important to approach the review process with empathy and avoid bias towards the author or their code. This ensures that feedback is constructive and helpful.
Provide suggestion (not just critique): Providing suggestions for improvement instead of just critiquing the code can make the review process more constructive and help the author improve their code.
Provide references/samples with comments where possible: Providing references or sample code can help the author understand the suggested changes better.
Seek the author's perspective before recommending a large refactor: Before recommending a large refactor



Source Control
finish the answer
, it's important to seek the author's perspective to understand their reasoning and any constraints they may be working within. This can help to find alternative solutions that may be more feasible or effective.

Avoid Perfectionism (balance between code quality, performance, and developer time/effort): It's important to balance code quality, performance, and developer time and effort when reviewing code. Striving for perfectionism can be counterproductive and may lead to diminishing returns.
Ensure the best review quality (If you don’t feel qualified to do some part of the review, let the author know or delegate to another reviewer): It's important to ensure that the review is of the highest quality possible. If a reviewer feels unqualified to review a particular aspect of the code, it's important to let the author know or delegate that aspect of the review to another reviewer.
Review Coverage:

Standard language-specific checklist: A standard language-specific checklist can ensure that the code follows industry best practices and standard conventions for that language.
Compliance with High-Level Design: Ensuring compliance with the high-level design can help to ensure that the code fits within the overall architecture and design of the system.
Low-Level Design: Reviewing the low-level design can help to ensure that the code is efficient, easy to maintain, and follows industry best practices.
Unit Tests Quality: Reviewing the unit tests can ensure that they are effective and provide sufficient coverage for the code.
Naming and Organization: Ensuring that the code is well-organized and has clear and meaningful names can help to improve readability and maintainability.
Comments: Reviewing the comments can ensure that they are clear, concise, and provide helpful information to the reader.
Consistency: Ensuring consistency across the codebase can help to improve readability and maintainability. This includes consistency in coding style, naming conventions, and overall design.




## https://github.com/mawrkus/pull-request-review-guide


## https://github.com/google/eng-practices/blob/master/review/index.md

I. Code Review Process

A. Preparation

Establish a clear review process
Set a timeline for the review process
Define the scope of the review
Determine the roles of the participants
B. Review

The author should share the code with the reviewer
The reviewer should review the code and provide feedback
The author should address any issues raised in the feedback
The reviewer should confirm that the changes have been made
C. Follow-Up

The reviewer should follow up with the author to ensure all changes have been made
The author should provide a final version of the code for the reviewer to approve
II. Code Review Guidelines

A. Code Structure

Follow the coding standards
Use consistent formatting
Keep functions short and focused
Avoid duplicating code
B. Security

Validate user input
Check for injection attacks
Use secure communication channels
Use secure authentication mechanisms
C. Best Practices

Use meaningful variable and function names
Use version control
Test the code thoroughly
Document the code

D. Reviewer Feedback

Provide clear, concise feedback
Offer constructive criticism
Provide suggestions for improvement
Follow up with the author

E. Author Response

Respond to feedback in a timely manner
Address all issues raised
Provide explanations for decisions made
Follow up with the reviewer
F. Communication

Be respectful and professional
Use a collaborative approach
Ask questions when needed
Provide context for feedback
G. Timeline

Conduct the review in a timely manner
Stick to the agreed-upon timeline
Ensure that the review does not hold up the development process

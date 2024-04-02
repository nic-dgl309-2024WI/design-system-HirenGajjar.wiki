# Testing Outback Nursery home page
## Quality Assurance Testing 

<p>

Breaking down the quality assurance audit into four major components, I start with User Experience Testing, which can be further divided into navigation testing, functionality testing, content assessment, and brand consistency.

</p>

1. Navigation Testing:
- Ensuring all links and buttons function properly is crucial. However, during testing, we noticed an issue with the copyright text in the footer behaving like a link instead of plain text. Additionally, social media links required manual testing due to restrictions from the robots.txt file.

2. Functionality Testing
- The site lacked HTML semantic structure as the email input and button were not enclosed within a form tag and lacked labels, failing to meet functionality standards. However, there were no issues with hover states or modals.

3. Content
- I utilized a VS Code extension called 'Code Spell Checker' to catch typos during development. Instances like misspelled words in comments and non-dictionary terms such as 'Tree-rific' were flagged as warnings.

4. Brand Consistency
- From the outset, I aimed to create a calm and trustworthy product. The website maintains consistent branding with fonts, sizes, and colors throughout, except for the "Contact Us" section, which may vary according to user opinion.


* In response, I manually tested all social media links, which functioned properly. In the footer, I replaced the copyright text with a paragraph tag for HTML semantic standards. Additionally, I corrected spelling errors in comments and ensured proper HTML semantic structure by wrapping input and button elements with labels inside form tags.

## HTML and CSS code validation
### Accessibility testing
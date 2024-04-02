# Testing Outback Nursery home page
## Quality Assurance Testing 

<p>

Breaking down the quality assurance audit into four major components, I start with User Experience Testing, which can be further divided into navigation testing, functionality testing, content assessment, and brand consistency.

</p>

1. Navigation Testing:
- Ensuring all links and buttons function properly is crucial. However, during testing, I noticed an issue with the copyright text in the footer behaving like a link instead of plain text. Additionally, social media links required manual testing due to restrictions from the robots.txt file on W3 validator.

2. Functionality Testing
- The site lacked HTML semantic structure as the email input and button were not enclosed within a form tag and lacked labels, failing to meet functionality standards. However, there were no issues with hover states or modals.

3. Content
- I utilized a VS Code extension called 'Code Spell Checker' to catch typos during development. Instances like misspelled words in comments and non-dictionary terms such as 'Tree-rific' were flagged as warnings.

4. Brand Consistency
- From the outset, I aimed to create a calm and trustworthy product. The website maintains consistent branding with fonts, sizes, and colors throughout, except for the "Contact Us" section, which may vary according to user opinion.

In response, I manually tested all social media links, which functioned properly. In the footer, I replaced the copyright text with a paragraph tag for HTML semantic standards. Additionally, I corrected spelling errors in comments and ensured proper HTML semantic structure by wrapping input and button elements with labels inside form tags.

## HTML and CSS code validation

<p>

The quality of the code was determined by HTML and CSS validation through online tools, and here's a summary of the same.

</p>

1. HTML Code
- Surprisingly, the majority of the code adhered to a high level of HTML semantics, as per performance testing, which will delve into shortly. However, two types of errors were found by the validator. The first error was the direct use of anchor tags under unordered lists, which breaks HTML semantics. The second error was the use of H4 headers instead of H3.

- HTML Validation Before

![HTML Validation Before](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/HTML%20Validation%20Homepage.webp)
- HTML Validation After

![HTML Validation After ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/HTML%20Validated%20Homepage.png)

2. CSS Code
- There were some surprises in the CSS code. The CSS validator flagged errors on certain values of the align-items and flex-direction properties. Moreover, according to the validator, using 'auto' as a value for padding is invalid, resulting in nine errors for utilizing 'auto' as a value for padding utility classes. Additionally, warnings were issued for repetitive use of color values using variables.

To address the CSS errors and warnings, I commented out a few classes. It's worth noting that warnings are ignored at this point in time.

- CSS Validation Before

![CSS Validation Errors Before](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/CSS%20Validator%20style.png)
![CSS Validation Warnings Before ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/CSS%20Validator%20Warnings.webp)
- CSS Validation After

![CSS Validation After ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/CSS%20validation%20after.png)

## Performance testing

<p>

Further, the performance testing includes page load speed, mobile responsiveness, and browser compatibility using two online testing tools: Pingdom and PageSpeed.

</p>

1. Page Load Speed
- According to PageSpeed insights, the site scored 74 on desktop devices but dropped to 71 on mobile screens, with loading times of 3.9 seconds and 4.8 seconds respectively. While both tests scored well on Best Practices (96) and SEO (80), the overall score was affected by performance and accessibility issues.

- One notable issue highlighted by the tool is the recommendation to use WebP and AVIF image formats instead of JPEG or PNG. Additionally, the diagnostics revealed a significant amount of unused CSS rule sets.

- On Pingdom, the site received a high rating of 82, with a load time of only 357 milliseconds. The site performed well on several fronts, including avoiding empty src or href attributes, placing JavaScript at the bottom, reducing the number of DOM elements.

- However, issues were flagged such as the use of H3 tags instead of H4, as discussed in the HTML code validation, and the direct use of anchor tags under unordered lists.

2. Mobile Responsiveness
- PageSpeed insights flagged major issues with mobile responsiveness, including low contrast ratios between background and foreground colors. Additionally, on mobile screens, the hero section's largest contentful element painted within the viewport, indicating a lack of content beyond the header and call-to-action.

3. Browser Compatibility
- Both tools rated cross-browser compatibility highly, indicating consistent HTML semantics throughout and good responsiveness. However, the desktop view with a map location using an 'iframe' tag lacked a title attribute.

- The point here to note is on both testing tool, site was graded lower for accessibility, specially for mobile devices, althought it imporoved for desktop devices after some semantic changes , on mobile devices it it still graded low.

To address these issues, I took the following steps: I utilized H3 tags where necessary, wrapped input and button elements with labels inside form tags, changed image formats to WebP, and added a title attribute to the 'iframe' tag.

- PageSpeed Insight Mobile Before

![PageSpeed Insight Mobile Before](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/PageSpeed%20Mobile%20Before.jpg)
- PageSpeed Insight Desktop Before

![PageSpeed Insight Desktop Before ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/PageSpeed%20Desk%20Before%20.jpg)
- PageSpeed Insight Mobile After

![PageSpeed Insight Mobile After ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/PageSpeed%20Mob%20After%20.jpg)
- PageSpeed Insight Desktop After

![PageSpeed Desktop After ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/PageSpeed%20Desk%20After%20.jpg)
- PingDom Before

![PingDom Before ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/Pingdom%20Before.png)
- PingDom After

![PingDom After](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/Pingdom%20After.jpg)


### Accessibility testing

- Lastly, in the accessibility testing conducted with the web accessibility evolution tool, six errors were identified, mainly revolving around missing labels (four instances), missing form tags (two instances), and missing HTML semantics. Apart from these issues, everything else appeared to be in good order.

Addressing these issues was straightforward; I simply added the necessary labels and form tags where needed.

- WebAim Before

![WebAim Before](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/WebAim%20Before.jpg)
- WebAim Intermediate

![WebAim Intermediate ](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/Accessibility%20testing%20before.png)
- WebAim After

![WebAim After](https://github.com/nic-dgl309-2024WI/design-system-HirenGajjar/blob/main/images/WebAim%20After.jpg)

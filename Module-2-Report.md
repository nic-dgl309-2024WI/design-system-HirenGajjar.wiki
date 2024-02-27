# Report and project revisions

## Tasks📋

### Week 3 (Design system template)📄

* Introduction to the Design System
* Block Element Modifiers and Namespaces
* Global styling and variables 
* Discuss Week's Assignment

### Week 4 (Colors and Accessibility)🎨

* EnChroma Color Blind Test
* Color theory 
* Color Psychology and culture
* Accessibility and color independence 
* Testing contrast on WebAIM
* Selecting colors
* Color page Examples
* Discuss Week's Assignment

### Week 5 (Typography and Accessibility)🔤

* Individual quiz and group quiz
* Typography anatomy and basics
* Serif vs Sans serif
* Letters and accessibility
* Words and CSS Properties
* Paragraphs (Leading, Justification and Indent)
* Typeface vs Font
* General rules for selecting typefaces
* Typography games
* Typography page examples
* brief discussion on presentation

### Week 6 (Time for Avengers to present)📊

* Instructions on what and how to present
* Brief on Presentation checklist
* Individual Presentation
* Review on presentations

### Week 7 (Reading break and review)📖☕

* Summaries feedback from group and instructor
* Revision and making changes as per review
* Module report

## Feedback📝

### During the group presentation, I identified several significant issues, which I categorized into two main categories for each page, meeting the requirements outlined in the instructions, with a focus on accessibility for users.📊

#### Starting with the template page📄:

##### For wide-screen devices:🖥️

1. Proper layout: ✅
2. Link to about page: ❓ (missing on wide screen)
3. Active page identification: ❌
4. Side navigation: ✅
5. Hover state: ✅
6. Accessibility requirements: ✅
7. Linked to correct pages: ✅

##### For mobile screens:📱

1. Navbar icon and identifier: ✅
2. Hamburger menu functionality: ✅
3. Links to About Me and demo site: ✅
4. Hover state: ✅

#### Secondly, for colors page 🎨

1. Active page link: ✅ 
2. Are colors appropriate for the client? ❓(Review from instructor: Accent colors need to be reviewed.)
3. Neutral color tone: ✅ 
4. Class name for each color: ❌ 
5. Multiple class names for each color: ❌ 
6. Code for colors: ✅ 
7. List of each color used: ✅ 
8. Do descriptions clarify the use of each color? ❌
9. Are correct color combinations identified? ✅❌ (Only basic combinations were present, there can be more possible combinations.)
10. Text on top of background: ✅ 
11. Labels meet accessibility standards: ✅ 
12. Meet the contrast ratio: ✅ 

#### Third in list is Typography page 🔤

1. Active page link: ✅ Yes
2. Is Heading typeface appropriate for client? ❓ (Here, I selected three fonts, all of them are sans-serif with negligible difference in appearance.)
3. Is body text typeface accessible? ❌
4. A-Z in all caps for all typeface: ✅ 
5. Class name for typeface: ✅ 
6. Defined selection for fonts: ❌ 
7. Use of each font: ❌ 
8. Utility class for each font: ✅❌  (There were utility classes for font, font size, and font weight but not for headings and their combinations.)
9. The visual difference between each font, with example: ✅❌ (In review, the major issue was to identify the difference between fonts, as 'Roboto' and 'Epilogue' fonts are almost visually identical.)
10. Are fonts applied to the design system? ✅

#### Last, reviewing overall code 👨‍💻

1. Files setup: ✅ 
2. Variables: ✅ 
3. Utility classes for each variable: ✅ (Although there were clear instructions to write utility classes in the system.css file, I missed it completely, and they were in the design-system.css file.)
4. Namespace: ❌
5. CSS rules and comments: ❌ 
6. Variables in use: ✅ 
7. Comments in HTML code: ✅ 
8. Is BEM used correctly? ❌
9. Is BEM used consistently? ❌

###### Summary 📋

<p>

Looking back, I realized I had a minor issue with my eyesight that week, so I decided to stick with neutral colors like white backgrounds with black text for better visibility. However, throughout the presentation, I found that most of my work didn't quite meet the minimum requirements mentioned in the instructions. When it came to colors, most of my choices were deemed okay, as I aimed to create a calm and trustworthy brand image. However, I needed to rethink my accent color choice and find a better way to represent color combinations. On my typography page, I faced major issues. I ended up choosing three fonts, all sans serif and almost identical visually. In response, the instructor suggested using only two fonts or replacing 'Roboto' with a different serif option. I also struggled to visually represent the use of utility classes on my page, even though I used them consistently in my code. Moving forward, I need to organize these classes better by relocating them to the system.css file. Furthermore, I received feedback to name variables logically, such as starting all typeface-related CSS property variables with "--font", except for font family. Similarly, I need to avoid using identifiers like 'bg' in my background color variable names for clarity. Lastly, I realized I completely missed implementing the Block Element Modifier (BEM) methodology. Neither my class names followed BEM, nor were they consistent. This shows the importance of paying attention to naming conventions for better organization and consistency in coding practices.💡

</p>

## Revisions🔍

### In response to the feedback, I made the following changes:📜

1. I began my revision process by thoroughly reading through all the instructions provided for each week. This allowed me to avoid repeating any previous mistakes. 📌
2. Starting with the template page, I made several enhancements:📌
* Added an active state link for both screen sizes.
* Ensured the link to the 'About Me' page was fully functional.
3. On the color page, I made the following improvements:📌
* I carefully reviewed my color choices to meet contrast ratio requirements.
* Gave appropriate class names and avoided using terms like 'bg' or 'text'.
* Devised a plan to represent the use of each color and all possible color combinations, along with their respective class names, making it easier for users to understand their usage.
4. Adjusted the accent color to ensure it meets accessibility standards and is suitable for users. 📌
5. Moving on to the typography page, I made the following adjustments:📌
* Choose three different fonts, replacing 'Roboto' with 'Playfair Display', as an alternative that provides a clearer visual distinction.
* Addressed the accessibility issue by using Open Sans as the body text.
* Added examples of font size, font weight, and font family usage, along with their corresponding class names. 
* Added a dedicated section showcasing each font's use cases and examples of headings with their respective utility classes.
6. In terms of code improvements, I did the following:📌
* I refined the class namespace as per the instructions.
* Relocated utility classes to the'style.css' file for better organization.
* Added comments to each CSS class for clarity.
* Implemented BEM where necessary in the code, ensuring consistency and correctness throughout.
7. Overall, these revisions have resulted in a more polished and refined project, addressing previous shortcomings and ensuring a more effective and user-friendly experience.📌

## Reflection📚

### What did I learn? 

<p>
During the revision process, I learned how important it is to pay close attention to the details. I realized that meeting the minimum requirements and following design principles are key to making a project successful. I also learned more about choosing colors, picking fonts, and writing code in a way that's easy to understand and use.🔔
</p>

### What would I do differently?

<p>
Looking back, I would have been more careful to make sure my work met all the requirements right from the start. I would have spent more time picking fonts that looked different from each other to avoid confusion. I also would have used a method called BEM to name things consistently in my code. 🔄
</p>

###  Was anything unclear in the instructions? Did anything really 'click' with me in this part of the project? 

<p>
The instructions were pretty clear, but I realize now that I may have missed some important details. The revision process helped me understand why things like naming conventions are so important. It all makes more sense to me now. 💡
</p>

### How am I feeling about the project overall? Any concerns?

<p>
No considerable concerns at this point in time, and I'm feeling energized after consolidating from the reading break and getting back to work.💪
</p>
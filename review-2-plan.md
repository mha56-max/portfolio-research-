# Review 2 — Portfolio Plan

## Project overview

**Portfolio purpose:** Create a personal professional portfolio that presents my academic work, marketing-related skills, and selected projects in one clear, easy-to-navigate place.

**Target role:** Marketing Research Intern

**Primary audience:** Hiring managers and recruiters reviewing internship candidates.

**Main goal:** Help visitors quickly understand my interests and strengths, review examples of my work, and find my résumé and professional profiles.

## Design research and direction

I considered two general portfolio approaches:

1. **Traditional résumé-style layout:** A straightforward page organized around education, experience, skills, and contact information. This is familiar and easy to scan, but it can make project work feel secondary.
2. **Project-focused portfolio layout:** A clean landing page with a short introduction, clear project sections, and links to supporting work. This makes it easier for a visitor to see examples and understand how I approach a project.

**Chosen direction:** A clean, modern, one-page portfolio with simple navigation and project-focused sections. The design should feel organized and professional without distracting from the work. I plan to use HTML, CSS, and JavaScript and publish the site with GitHub Pages.

## Planned content

- **Introduction:** A concise overview of my academic direction and interest in marketing research and product marketing.
- **Résumé:** A link to a current résumé, once the final version is ready.
- **Projects:** Selected class and individual projects, including the Clean Cut Brand Studio project. A DJ Service project may be included only as a clearly labeled group-project contribution, separate from my personal portfolio identity.
- **Skills:** Relevant research, communication, writing, branding, and digital tools that I can accurately demonstrate.
- **Professional links:** Links to professional profiles and project repositories when the correct public URLs are ready.
- **Contact:** A professional contact method that does not expose unnecessary personal information.

## User stories and success checks

| User story | Success check |
|---|---|
| As a hiring manager, I want to understand the portfolio owner's interests quickly so I can decide whether to explore further. | The introduction clearly states the portfolio's focus and is easy to find from the top of the page. |
| As a recruiter, I want to find the résumé without searching through every project. | The résumé link is clearly labeled and opens the intended file. |
| As a visitor, I want to review a project and understand the owner's contribution. | Each project has a short explanation, relevant skills, and a working link; group work is labeled honestly. |
| As a visitor using a phone, I want to navigate the portfolio comfortably. | Navigation and project sections remain readable and usable on a small screen. |
| As a visitor using a keyboard, I want to reach every important link and section. | Interactive elements can be reached and used with the keyboard, with visible focus indicators. |

## React component and state idea

If the portfolio is developed with React, I could create a reusable `ProjectCard` component to display each project consistently. Each card could show the project title, a short description, the skills demonstrated, and a link to the project.

A simple filter could use React state to let visitors view projects by category, such as branding, research, or web development. The selected category would be stored in state, and the displayed project cards would update when the visitor changes the filter. If the site remains a simple static HTML/CSS/JavaScript project, the same project-card layout and filtering behavior could be implemented without React.

## Accessibility, mobile, and privacy checks

Before publishing, I plan to:

- Test the page at phone and desktop widths.
- Check that text is readable and that navigation does not overlap or become difficult to use on a small screen.
- Navigate the site using only a keyboard and confirm that links have visible focus states.
- Use clear headings, descriptive link text, and appropriate alternative text for meaningful images.
- Check that all links work and that project descriptions accurately explain my role.
- Avoid publishing private information, personal account details, or other people's contact information.
- Make sure any résumé or contact details shared publicly are intentional and appropriate for a professional portfolio.

## AI review and verification

AI can help review the portfolio's organization, clarity, accessibility checklist, and wording. I will treat AI suggestions as feedback rather than verified facts. I will check project details, links, and claims against my own work and the original sources before publishing. The portfolio should represent my actual contributions and skills, not imply experience I do not have.

## Measuring whether the portfolio works

I will ask a few people to complete simple tasks, such as finding the résumé, opening a project, and locating the contact section. I will note whether they can complete each task without help, where they hesitate, and what they find confusing. I can use that feedback to improve navigation, labels, and page organization. I will also test the published site on a phone and desktop and verify that the links continue to work.

## Peer feedback

**Feedback received:** Add classmate feedback here after it has been received.

**Changes made or considered:** Record the suggestion, whether I fixed it, plan to investigate it, deferred it, or chose not to use it, and briefly explain the decision. Link the related GitHub issue or pull request when available.

## Links to add before publishing

- Résumé: [Add final public résumé link]
- Clean Cut / Brand Studio project: [Add the correct repository or project link]
- Professional profile: [Add the correct public profile link]
- Other selected project: [Add link and clearly describe individual or group contribution]

---

*This public plan describes the portfolio's intended audience, structure, design, and testing approach. Personal career reflection and other private assignment responses should remain in the course submission rather than this public repository.*

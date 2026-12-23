# MurciaSalud: accessibility review

**Author:** [Patrícia Magrinho](https://pim-ux.github.io/Portfolio/)

**Date:** 23 December 2026

## Scope

<table>
  <tr>
    <th scope="row" align="left">Website</th>
    <td><a href="https://www.murciasalud.es/">murciasalud.es</a></td>
  </tr>
  <tr>
    <th scope="row" align="left">Type of site</th>
    <td>Health portal of the Region of Murcia (Spain)</td>
  </tr>
  <tr>
    <th scope="row" align="left">Pages</th>
    <td>Home page. The contact page is still to be confirmed</td>
  </tr>
  <tr>
    <th scope="row" align="left">Standard</th>
    <td>WCAG 2.1, levels A and AA</td>
  </tr>
  <tr>
    <th scope="row" align="left">Method</th>
    <td>Keyboard test and review of the page code, focus order, text contrast and headings, with AI support</td>
  </tr>
</table>

This is a sample review. It is not a conformance statement for the whole website.

## Summary

- **Home page:** 5 WCAG failures and 6 recommendations
- **Contact page:** 2 problems to confirm
- Screen reader tests are still to be done

## Home page: WCAG failures

[View page](https://www.murciasalud.es/)

| Problem | Who is affected | Success criterion | Priority | Solution | Evidence |
|---|---|---|---|---|---|
| **The "skip to content" link is not visible when it receives focus.** It works with Enter, but the header covers it | Keyboard users who can see the screen do not know where the focus is or that the link exists | [2.4.7 Focus Visible (AA)](https://www.w3.org/WAI/WCAG21/Understanding/focus-visible) | High | On focus, show the link above the header, for example `position: fixed; top: 0; z-index: 9999`. Keep only one skip link: there are two | [Figure 1](#evidence) |
| **The drop-down lists have no role.** "Áreas de Salud", "Sanidad ambiental" and four more receive focus, but they are `<span tabindex="0">` with no role | Screen reader users do not know that these items open a list | [4.1.2 Name, Role, Value (A)](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value) | High | Use `<button aria-expanded="false" aria-controls="…">` and update `aria-expanded` when the list opens | Seen in the page code |
| **Links with the same generic text.** Each news card has a "Leer más" link that leads to a different page. The news title is only in the heading | People who browse by a list of links cannot tell them apart | [2.4.4 Link Purpose (In Context) (A)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context) | High | Put the link on the news title, or use `aria-label="Leer más: [news title]"` | Seen in the page code |
| **The news image is a link that opens the enlarged image, and its name does not say so.** The link name is only the description of the image | Screen reader users expect to open the news item | [2.4.4 Link Purpose (In Context) (A)](https://www.w3.org/WAI/WCAG21/Understanding/link-purpose-in-context) | Medium | Remove the link. If enlarging the image is needed, name it: `aria-label="Ampliar imagen: [description]"` | [Figure 2](#evidence) |
| **The logo image has no `alt`.** The link around it does have a name ("Ir a MurciaSalud") | Some screen readers may announce the image as unlabelled | [1.1.1 Non-text Content (A)](https://www.w3.org/WAI/WCAG21/Understanding/non-text-content) | Low | Add `alt=""`, because the link already has a name | Seen in the page code |

### Evidence

**Figure 1. After pressing Tab once, the skip link has focus but nothing is visible.**

![Home page after pressing Tab once. The skip link has focus but is not visible](images/skip-link-focus-not-visible.png)

**Figure 2. The focused news image opens the image file. The cookie banner covers part of it. Photos are blurred.**

![News image with keyboard focus. The cookie banner covers the lower part](images/image-link-and-cookie-banner.png)

## Contact page: problems to confirm

[View page](https://www.murciasalud.es/en/web/cuidar-y-paliar/contacto)

These problems come from an earlier manual review and still need to be confirmed on the current version.

| Problem | Who is affected | Success criterion | Priority | Solution | Evidence |
|---|---|---|---|---|---|
| **Required fields are not identified in the code** | Screen reader users find out only after an error | [1.3.1 Info and Relationships (A)](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships), [3.3.2 Labels or Instructions (A)](https://www.w3.org/WAI/WCAG21/Understanding/labels-or-instructions) | High | Add `required` to each required field and show it in the label | To add |
| **Labels are not correctly associated with their fields** | Screen reader users do not hear the name of the field | [1.3.1 Info and Relationships (A)](https://www.w3.org/WAI/WCAG21/Understanding/info-and-relationships), [4.1.2 Name, Role, Value (A)](https://www.w3.org/WAI/WCAG21/Understanding/name-role-value) | High | Connect each label with `for` and `id`. Use `aria-describedby` only for help or error text | To add |

## Home page: recommendations

These points are not clear WCAG failures.

| Observation | Suggestion |
|---|---|
| The cookie buttons are the last elements in the focus order (after more than 50 others), although the banner is visible from the start and covers part of the focused content | Place the banner at the start of the page code |
| Headings use an `aria-level` equal to their own level, for example `<h1 aria-level="1">` | Remove `aria-level` |
| The `h1` and `h2` are visually hidden | Show a visible main heading |
| The link inside the cookie text is not underlined. Its contrast with the surrounding text is 4.67:1, above the 3:1 in [technique G183](https://www.w3.org/WAI/WCAG21/Techniques/general/G183) | Underline links inside text |
| There are empty headings: `<h3></h3>` in the medical history banner and in the carousel | Remove them or add text |
| The carousel buttons are named "Ir a la diapositiva 0", "1", "2"… | Start at 1 and add the slide title |

## Still to test

- NVDA and VoiceOver
- The two problems on the contact page
- Zoom, small screens and text spacing

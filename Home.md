For this WCAG Audit I chose to review the [HEMA](https://www.hema.nl/) website.

I checked out/tested:
- The accessibility and what the failed and passed audits are
- The keyboard navigation
- A screen reader
- The interactive elements
- The heading and the landmarks


# Accessibility
After doing an accessibility analysis scan using Lighthouse in Google Chrome, this was the result on how accessible it was.

<img width="1470" height="956" alt="Screenshot 2026-10-20 at 21 24 35" src="https://github.com/user-attachments/assets/9d452dae-9ef9-4bcb-9d46-a806dba6d059" />

### Passed audits
- **`<html>` element has a `[lang]` attribute**
  - Because the `<html>` has the `[lang]` attribute it means that users can decide to switch the language of the website to one that they are fluent in or can understand
  - The reason why this is important in because without that attribute, users won't be able to switch the language at all and the browser will just assume that the original language was the default 

- **`[user-scalable="no"]` is not used in the `<meta name="viewport">` element and the `[maximum-scale]` attribute is not less than 5**
  - Because of this, users that have problems seeing/reading small text can zoom in the webpage to read smaller text better by making them bigger and easier to read.
  - The reason why this is important is because if they were to have it in the `<meta name="viewport">` element that would mean that people that can't read smaller text, won't be able to zoom in on the text they would like to read.

- **Using ARIA attributes in roles where they are prohibited can mean that important information is not communicated to users of assistive technologies**

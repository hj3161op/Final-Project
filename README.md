# Realtor Company Website

This is a webpage for a realtor company, where you can learn about us on the home page, view available houses, and see what your mortgage would cost on a separate page.

### [11/22/26]
- Git repository created
- home.html created
- houses.html created
- mortg.html created
- javascript.js created
- README.md created
- style.css created
- Navigation links between HTML pages created

### [11/29/26]
- Added a changelog to README.md
- Filled in the missing changelog entry for 11/22/26
- added a images subfolder and 6 images
- Created 6 property listing cards for houses.html
- Made clicking a card open mortg.html with URL query parameters for the selected house
- Updated style.css with a responsive grid layout that dynamically adjusts columns based on screen resolution
- Made each card keyboard-navigable via Tab with visible focus states
- Added header instructions so it is clear the cards are clickable
- Added a checklist for Nielsen's Heuristics
- Fixed a typo in the nav links where it was trying to go to morg.html instead of mortg.html

### [12/07/26]
- Added mortgage autofill and a payment estimate.
- Added a live home filter and additional headed sections.
- Updated the home page and project README.
- Change a little bit of the CSS

### [12/08/26]
- Updated README.md
- Added Nielsen's Heuristics evaluation section
- Added JavaScript interaction documentation
- Added user testing results
- Added accessibility testing documentation
- edited houses.html and style.css to make it more clear you can clikcon a home listing


# Nielsen's Heuristics

## Visibility of System Status
The mortgage calculator immediately displays the estimated monthly payment after the user enters information and clicks calculate. This lets users know their action was successful.

Works well:
- Results appear directly below the calculator.

Could improve:
- A confirmation message could be displayed when house information is auto-filled.

## Match Between System and the Real World
The website uses real estate terminology such as bedrooms, bathrooms, house price, down payment, and mortgage payment. These are terms home buyers already understand.

Works well:
- Labels match common real estate language.

Could improve:
- Some financial terms could include short explanations for first-time buyers.

## Consistency and Standards
Navigation remains the same across all pages and property cards follow the same formatting.

Works well:
- Users can move between pages without learning a new layout.

Could improve:
- Card information could be arranged more consistently between listings.

## Recognition Rather Than Recall
Users can see available homes and click one to automatically populate mortgage information instead of manually remembering values.

Works well:
- Reduces typing and memorization.

Could improve:
- Highlighting the selected property would make it even clearer.

## Flexibility and Efficiency of Use
The house selection feature automatically transfers information into the mortgage calculator.

Works well:
- Saves time and reduces data entry.

Could improve:
- Additional filtering options could further speed up searches.

## Aesthetic and Minimalist Design
The website uses a simple card layout with a responsive grid that adjusts from one to three columns depending on screen size.

Works well:
- Information is easy to scan.

Could improve:
- Some spacing could be increased on smaller screens.

# JavaScript Interactions

## Mortgage Calculator
Technique: Form Processing and DOM Manipulation

The mortgage calculator reads user inputs, performs a mortgage payment calculation, and updates the page with the estimated monthly payment. This helps users quickly estimate housing costs without leaving the website.

The calculation uses:
(((houseCost - downPayment) * monthlyRate * (1 + monthlyRate)^months) /
(((1 + monthlyRate)^months) - 1))

A named function is used to perform the calculation and display the result.

## Housing Filter
Technique: Live Filtering

The housing filter allows users to narrow available homes based on maximum price and minimum bedrooms. As values change, listings that do not meet the criteria are hidden.

This helps visitors quickly find properties that match their needs without manually reviewing every listing.

## House Selection Autofill
Technique: URL Parameters and Automatic Form Population

When a user clicks a house listing, the house price is passed to the mortgage calculator page using URL parameters. The calculator then automatically fills the price field.

This reduces user effort and improves efficiency by eliminating manual data entry.

#user testing

## Test One
User started on the homepage and navigated to the homes page and mortgage calculator. They successfully completed the main task of viewing homes and calculating a mortgage payment.

Issue discovered:
The user did not realize the house cards were clickable. After being told, they used the feature successfully.

Change made:
made the text explaing you can click on each listing more visible.

## Test Two
User followed the intended navigation path without assistance. They were able to browse homes, use the housing filter, and calculate a mortgage payment.

Issue discovered:
No major issues were reported.

What we learned:
The navigation layout and filtering system were easy to understand for a first-time visitor.

# Accessibility Testing

The website was tested at 375px and 1200px screen widths.

375px:
- Navigation remained usable
- No horizontal scrolling occurred
- Property cards stacked into a single column

1200px:
- Property cards displayed in multiple columns
- Content remained readable

Keyboard Testing:
- Tab navigation was tested on all pages
- Navigation links were reachable
- Property cards could receive focus
- Focus indicators were visible
- Buttons and form elements were accessible
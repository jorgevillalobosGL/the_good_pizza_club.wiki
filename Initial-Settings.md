# Some Initial Settings Decisions:
### Repository Specifications:
Just 2 Main Branches (`'Main'`, `'Develop'`), Semantic Commits, And a different branch for upload new code to the repository.

### Angular 12: 
This will be the JS framework I work, so the idea is implement the project in the last Angular version.

### Bootstrap 5: 
This will be useful for quick css class changes, and probably I will use and adapt some of its components.

### Color and Typography: 
I include this in the initial setups in order to have Bootstrap Theme colors as the project requires, also I set the  font-family from Google Fonts, the project uses 'Rowdies' and 'Red Hat Display'.

### Storybook.js:
I include this building UI components to isolate the different components I'm going to use in the project, probably I will use the same components described in Figma components.

### NGRX:
Checking the project it seems that it will has a Shopping Cart, so having some information in the State Management will be useful.

### Cypress:
I will test the different components using Unit Test using mainly Spectator and E2E test using Cypress, all this will be used be Circle CI.

### Lint:
Angular 12 does not bring Lint integrated, so the developer is free to handle the lint with any library, I decided use eslint, that in this Angular version replace tsLint.

### CircleCI: 
To implement Continuos Integration I decided to use CircleCI, the idea is a Easy Tool to help me check that the code is ok before merge it in my branches. It will run `Lint`, `Unit Tests` and `E2E Tests`.

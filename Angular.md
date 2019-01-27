<https://angular.io/>

For the benefit of developers who are not familiar with Angular, I would like to present the following:

# The HTML and CSS are contained in Angular Components:

 - spa/src/app/nested-css-grids-0
 - spa/src/app/nested-css-grids-1
 - spa/src/app/nested-css-grids-2

# Angular Component Architecture:

 - .html - contains HTML
 - .css | .scss | .less - contains CSS
 - .ts - contains TypeScript code for the component

# app.component = Angular "magic"

 - this is the main component and is embedded into index.html at run-time
 - this is where components and routing is added to the application.
 - "router-outlet" element - Angular's SPA placeholder

1. Install Node.js

<https://nodejs.org/en/>

2. Install Node Package Manager (NPM):

    >npm install -g npm

3. Install Angular CLI

<https://cli.angular.io/>

# Install Angular Globally

    npm install -g @angular/cli

4. Create Angular Application

    'ng new spa --routing'

5. Start Angular Application

    'ng serve'

6. Browser

    'localhost:4200'

# Angular Application Structure:

[Angular Application File Structure](https://github.com/RandyDaddis/nested-CSS-Grid-and-Flexbox-Playground/s/spa/src/assets/AngularApplicationStructure.png)

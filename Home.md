# Welcome to the Moonstone wiki!

## Storybook Links
See Moonstone components in action! 🎆

[Current Release](https://jahia.github.io/moonstone/)  
[Pre-release](https://moonstone-dev.netlify.app/)

## Creating Components and Contributing to the Moonstone Repository

### Technology and Libraries used in Moonstone
* React
* Typescript
* Storybook
* SCSS
* Jest
* React Testing Library
* CircleCI

For more general information about contributing to Jahia repositories, see the [CONTRIBUTING.md file in the repo](https://github.com/Jahia/moonstone/blob/develop/CONTRIBUTING.md).

Before adding a new component to Moonstone, or if you have any questions about components, please first ask in the #team-moonstone Slack channel to determine whether Moonstone is the correct place for the component.

Components should be designed by a designer prior to the component being developed. If you have an urgent need for a component that can’t fully go through the design process for Moonstone, you can add the component to Moonstone Alpha. Once the designers have time to review the component and finalize the design, it can be added to Moonstone with potentially updated style/functionality/API.

### Building New Components
* Moonstone uses the [gitflow branching methodology](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow). Create feature branches off of the develop branch. Branches should be named with the Jira ticket number, e.g., ‘MOON-555’.
* Commit messages should have this format: ‘MOON-jira_ticket_number: Short description in present tense’.
* These files should exist for each component:
  * [ComponentName].tsx with the actual React component code
  * [ComponentName].types.ts to contain the types and any type-related information
  * [ComponentName].scss with any styles
  * [ComponentName].stories.[tj]sx with the Storybook stories
  * [ComponentName].spec.[tj]s with tests for the component
  * [ComponentName].md with additional documentation
  * index.ts to export the component
* All components should be named in [PascalCase](http://wiki.c2.com/?PascalCase).
* Create a directory inside src/components for each new component. Any sub-components that cannot be used without a parent component should exist within the parent component’s directory. If the sub-component has its own SCSS, tests, types, etc., create a folder to contain its files within the parent component’s sub-directory.
* If you need to add a new library/dependency for your component, first ask in the #team-moonstone Slack channel.
* Import the new component in `src/component/index.ts`.

#### Writing the Component File (.tsx)
* All new components should be written in [Typescript](https://www.typescriptlang.org/)
* Use [function components](https://reactjs.org/docs/components-and-props.html#function-and-class-components) wherever possible
* If default values for the props are necessary, set them as [default parameters](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Default_parameters) in the function component definition
* Where it makes sense to allow the rendered root node element of a component to be dynamic, use the [`React.createElement` syntax](https://reactjs.org/docs/react-without-jsx.html) so that the user of the component can pass in their chosen HTML element and name this props `component`.
* For an example of this, see the [Typography component](https://github.com/Jahia/moonstone/blob/develop/src/components/Typography/Typography.tsx).
* Ensure that the [`displayName` property](https://reactjs.org/docs/react-component.html#displayname) is set for the component to ensure ease of debugging.

#### Types for Components (.tsx and .types.ts)
* Use an [object type alias](https://www.typescriptlang.org/docs/handbook/2/objects.html) to describe the props of the component in the .types.ts file.
* For each prop, use a [JSDoc comment](https://jsdoc.app/about-getting-started.html#adding-documentation-comments-to-your-code) to describe the prop. This is important as it will show in the API documentation for the component in Storybook.
* Name the type like this: `[ComponentName]Props`.
* Assign the generic type, `React.FC`, to the component in its `.tsx` file and pass in the component prop types defined in the `.types.ts` file to the generic.
* Type-checking with React PropTypes is not required because there is a babel plugin in the build process that converts the Typescript definition to PropTypes.

#### Styles (.scss)
* Use a modified version of the CSS BEM [http://getbem.com/naming/] naming convention for classes. However, instead of double underscores and dashes, use single underscores and dashes.
* All classes should be prefixed with `moonstone-`.
* We use the prefix because we don’t use CSS modules so that the build process of Moonstone can be simplified.
* For an example of this, see any existing Moonstone component `.scss` file.
* Write classes as flat as possible to prevent specificity issues which also allows them to be overridden more easily.

#### Stories (.stories.[tj]sx)
* Stories should be written in the CSF ([Component Story Format](https://storybook.js.org/docs/react/api/csf)) and use [template args](https://storybook.js.org/docs/react/writing-stories/args) wherever possible. Using template args allows usage of the [Controls](https://storybook.js.org/docs/react/essentials/controls) in stories out of the box.
* There should be a story to show each major usage/variant of a component.
* There should be a ‘playground’ story that allows the user to use the controls to quickly change the props and visually see the changes of the component.

#### Tests (.spec.ts)
* Use [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) for new components.
* Aim to write tests in a way that an end-user would use the component instead of [testing implementation details](https://kentcdodds.com/blog/testing-implementation-details).

### Pull Requests
* Ensure there’s an appropriate label on the PR. The label will be used to determine the version level to increment for the next release.
When merging a PR into the `develop` branch, use the "Squash and Merge" method so that the commit history is clean.
* After merging, the branch is automatically deleted on Github.

### Releasing
* Documentation on how to perform a release can be found [here](https://confluence.jahia.com/display/PR/Moonstone+Release+Process)
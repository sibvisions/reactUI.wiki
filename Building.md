In this building section I will explain, how to build the ReactUI with or without it's extensions.

# ReactUI with CSS-Designer
The ReactUI always comes with the [CSS-Designer](https://github.com/sibvisions/reactUIDesigner), as it is dependency of this project.

To build it, simply use the `npm run build` command. To enable the CSS-Designer write "useDesigner": true into your app.json file found in the public directory of the build.

# CSS-Designer Standalone
It is also possible to run the [CSS-Designer](https://github.com/sibvisions/reactUIDesigner) on it's own. To do that clone the project, now you can either run it directly via `npm start` or build it with `npm run build` and use it like that.

# Other branches
For another project, there are currently 2 more branches in this project, use the 'dev' and the 'pr-upgrade' branch to enable the functionality this project needs.
Because those branches are not public in npm yet you need to link those first.

With `npm link` you can make this project available as local dependency. More information is in the README file of the other project
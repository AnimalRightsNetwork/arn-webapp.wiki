# Contribution to the Animal Rights Network
## General
This application is a non-profit project, aimed to fuel the effectiveness of the animal rights community to create a more just and sustainable future. It is currently maintained by a single developer in his spare time. Contribution is highly desired to accelerate the development and the growth of this project.

The first target is to implement the network into the animal rights movement in Europe's capital of veganism: Berlin. It's going to be deployed on an [Uberspace](https://uberspace.de) using an [Apache web server](https://httpd.apache.org/) and a [MySQL database](https://www.mysql.com/) until higher server capacities are required.

## Tech Stack
The Animal Rights Network is developed in the [Ruby on Rails](http://www.rubyonrails.org) web framework, using [CoffeeScript](http://coffeescript.org) for client side code and [Sass](http://sass-lang.com) together with [Compass](http://compass-style.org) and [Susy](http://oddbird.net/susy) for styling.

Checkout [Ruby Monk](https://rubymonk.com/) for an introduction to _ruby_ and take a look at the free [Rails Tutorial Book](https://www.railstutorial.org/book) and the official [Rails Guides](http://guides.rubyonrails.org) to learn _Ruby on Rails_.

## Development Guidelines
The development of this project is aided by [git](https://git-scm.com) for version control, [GitHub](https://github.com) for collaboration and specification and the [test utilities](http://guides.rubyonrails.org/testing.html) offered by Rails. For each of these, some guidelines apply to ensure consistent and maintainable results.

### Release cycle
The development is structured into isolated releases which are first specified and then systematically implemented. Feature requests are welcome and will be integrated into the release cycle.

### GitHub
GitHub is used for specifying and organizing releases.

For every release, a [milestone](/AnimalRightsNetwork/arn-webapp/milestones) with a rough specification of the planned implementations is created. It describes an overview of the steps that have to be taken and specifies the desired functionality in the form of use cases and other requirements. After pulling and tagging a release into the _master_ branch, the pull request is referenced in the corresponding milestone before it gets closed.

To specify the exact requirements and structures, [issues](/AnimalRightsNetwork/arn-webapp/issues) with the ["specification" label](/AnimalRightsNetwork/arn-webapp/labels/specification) are created within the milestones and assigned to developers. The issues may contain URL tables, ER diagrams and other in depth descriptions of the desired results. The feature branches, belonging to a feature, are referenced in the issue, which then gets closed as soon as the the implementation is finalized and the feature is merged into the _develop_ branch.

### Git
Git is used for consistent and clear source control by committing frequently and expressively and using one _develop_ and many _feature_ branches.

The branching model in this project is inspired by the [GitFlow](http://nvie.com/posts/a-successful-git-branching-model/) but it's a little more compact:
- The [master](/AnimalRightsNetwork/arn-webapp) branch is only used for tagged releases and bug fixes and should only be modified via reviewed pull requests or for minor bug fixes after a release.
- The [develop](/AnimalRightsNetwork/arn-webapp/tree/develop) branch is where the current release is developed on. It should also only be modified via reviewed pull requests from feature branches or to merge bug fixes from master.
- The [feature branches](/AnimalRightsNetwork/arn-webapp/branches) are where the actual work happens. For every self-contained feature a feature branch is created where the development commits go. This is the only type of branch, where failing test cases are permitted. Before pulling it into the _develop_ branch, it should be tested and fully functional.

Commits should occur frequently and only after logical breaks like finishing the test cases for a feature or a specific model, setting up a new model with its migrations, implementing a helper method etc.. The commit messages should follow these [best practices](https://chris.beams.io/posts/git-commit/):
- The first line constitutes a concise, yet expressive subject of at most 50 characters. It starts capitalized, does not end with a period and uses the imperative mood like so: `Add integration tests for the "event" controller`
- If the commit is not trivial, a body text is added after a blank line with lines of up to 72 characters

### Testing
This project makes use of the [test driven development](https://en.wikipedia.org/wiki/Test-driven_development) concept. That means that the implementation of a feature begins with writing test cases, asserting the specified behaviour. These test cases are supposed to fail at first with the goal of making them pass by implementing the desired functionality. If necessary the code can be refactored after that.

Rails automatically generates the following kinds of test classes:
- [Model tests](http://guides.rubyonrails.org/testing.html#model-testing): Test validations and model functionality
- [Mailer tests](http://guides.rubyonrails.org/testing.html#testing-your-mailers): Test mailer functionality and mail content
- [Functional tests](http://guides.rubyonrails.org/testing.html#functional-tests-for-your-controllers): Test specific work flows for a controller by executing and evaluating request sequences

These test classes can be generated manually:
- [Helper tests](http://guides.rubyonrails.org/testing.html#testing-helpers): Test helper functions
- [Integration tests](http://guides.rubyonrails.org/testing.html#integration-testing): Test specific work flows by executing and evaluating request sequences
- [System tests](http://guides.rubyonrails.org/testing.html#system-testing): Simulate user interaction in a real browser

Rails also generates [fixture files](http://guides.rubyonrails.org/testing.html#the-low-down-on-fixtures) to specify test data.

### Editor
Having an editor with syntax highlighting and Rails support may help the development speed and satisfaction. I'm using [Vim](http://www.vim.org/) with [tmux](/tmux/tmux) and a bunch of plugins both on the production server and my local machine. My configuration files can be found [here](/Salatfreak/terminal-config).

## Disclaimer
I'm not an expert myself. Even though I'm studying computer science, I have no professional experience with Rails and web development in general. Please point out any bad practices, inconsistencies and general suggestions for improvement to me, so that I can grow as a developer and make this project even more maintainable, secure and successful. Breaking with these guidelines is not fatal. I will probably have to consult them myself every now and then to stay on the right track :stuck_out_tongue:
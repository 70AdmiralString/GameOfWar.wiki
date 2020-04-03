# Git and version control
## Main branches
- _master_: this is the published version of the app, only stable and fully tested versions of the app should appear here; no commits on this branch directly, only merges from _development_, and not before we have a complete enough application
- _development_: this is the main branch on which development is taking place; no commits on this branch directly, only merges from project branches (see below)

## How to work with the repository
These are the steps we should all follow when we work on this project. The goal of them is to keep the repository clean and to avoid getting mad with git conflicts when pushing our work to the repository.
- clone the repo locally
- fork from _development_ a new branch with a name representing the project you are working on (for instance, _relay_ for relay implementation)
- code
- test
- debug
- test again (and repeat these last two steps as necessary)
- clean your code (see Style below)
- once the new feature is working (or the bug that started the project has been fixed) and has been tested sufficiently well, push everything to the GitHub repo (you can also keep pushing every time you make a commit: the branch you are working on is just used for that project and only by you)
- create a pull request to merge to _development_

If a project you are working on gets too big, you might want to split it into smaller projects, each with its own branch. For instance, you might create a branch called _engine_ for the engine development and then use that as a template instead of _development_ for the whole engine development process. For example, you can fork from _engine_ a branch called _communication_ for implementing the communication. Once the communication is coded **and tested** you can merge _communication_ into _engine_ and move to the next subproject. Once the engine project is done **and tested**, we can merge _engine_ into _development_.

# Style and good coding practices
- Keep your code clean! The code should be readable without getting motion sickness or having your eyes crossing. This helps when you are working on someone's else code.
- Stick to the project's style guidelines (more later on).
- Python code should comply with PEP8 validation (https://www.python.org/dev/peps/pep-0008/).
- HTML/CSS should comply with w3c validation (https://validator.w3.org/).

## Python
**Use Python3**. We will be using the (not to strict) PEP8 Python3 style etiquette. See https://www.python.org/dev/peps/pep-0008/ for a full guide. In particular:
- Use 4 spaces per indentation level.
- Look on https://www.python.org/dev/peps/pep-0008/#indentation how to wrap long lines of code.
- Capitalize class names.
- Use UPPER_CASE_WITH_UNDERSCORES for constants.
- Use lower_case_with_underscores for variables, functions, class methods and arguments.
- Use an underscore at the beginning for private methods (and attributes), that is for methods that should not be accessed from the outside.
- BE CONSISTENT!
- **Comment everything you write**: all classes and methods should be preceded by a comment in the format `""" comment """` that explains what the class is and what are the parameters you are passing when creating an instance of it; same for every method: explain what the method does, what are the parameters and what the method returns. You can also use inline comments like `# comment` to comment a piece of code inside a method that needs better explanation.

### Safety and robustness
- Always wrap arguments that have to be accessed from the outside with a _get_ method to obtain the value of the argument and (if necessary) a _set_ method to set the value.
- Try to avoid using JavaScript as much as possible: this project is mainly a Python3 project.

## HTML/CSS
- Stick to the w3c guidelines http://w3.org and validate (https://validator.w3.org/) every page.
- Indent with two spaces every level.
- Use lowecase-with-dashes for classes and ids.
- Separate static files and libraries (brython, bootstrap,  etc.) from the html pages. This is a good practice in general, but will be useful in particular when we will have to develop the server side of the application.
- Try to avoid using JavaScript as much as possible: this project is mainly a Python3 project.
- BE CONSISTENT!
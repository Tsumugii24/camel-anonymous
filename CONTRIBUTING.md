# Contributing to CAMEL

Thank you for your interest in contributing to the CAMEL project! We're excited to have your support. As an open-source initiative in a rapidly evolving field, we wholeheartedly welcome contributions of all kinds. Whether you want to introduce new features, enhance the infrastructure, improve documentation, add more examples, implement state-of-the-art research ideas, or fix bugs, we appreciate your enthusiasm and efforts.

## Guidelines

### Contributing to the Code

If you're eager to contribute to this project, that's fantastic! We're thrilled to have your support.

- Follow the [Fork-and-Pull-Request](https://docs.github.com/en/get-started/quickstart/contributing-to-projects) workflow when opening your pull requests.

Make sure to mention any related issues and tag the relevant maintainers.

Before your pull request can be merged, it must pass the formatting, linting, and testing checks. You can find instructions on running these checks locally under the **Common Actions** section below.

Ensuring excellent documentation and thorough testing is absolutely crucial. Here are some guidelines to follow based on the type of contribution you're making:

- If you fix a bug:
  - Add a relevant unit test when possible. These can be found in the `test` directory.
- If you make an improvement:
  - Update any affected example console scripts in the `examples` directory, Gradio demos in the `apps` directory, and documentation in the `docs` directory.
  - Update unit tests when relevant.
- If you add a feature:
  - Include unit tests in the `test` directory.
  - Add a demo script in the `examples` directory.

We're a small team focused on building great things. If you have something in mind that you'd like to add or modify, opening a pull request is the ideal way to catch our attention.

### Contributing to the Cookbook Writing

We are excited that you want to contribute to our cookbook! The CAMEL cookbook is an essential resource for users, and we want to make sure that it remains high-quality, accurate, and helpful.

Here's how you can contribute to writing cookbooks:

#### 1. Writing the Cookbook

- Start in Colab: Begin writing your cookbook in Google Colab. Colab allows us to run interactive code and include explanations side-by-side, which is ideal for a practical, hands-on cookbook.
- Correctness: Ensure that the **LLM-generated responses are correct**. Each recipe in the cookbook should be verified with real code execution, and the results must be accurate.
- Clear and Concise Explanations: Provide clear explanations of the code, its purpose, and how it works. Make sure any complex logic or steps are well documented and explained in simple terms.
- Interactive Elements: Whenever applicable, add interactive code cells in Colab that users can directly run and modify.

#### 2. Reviewing the Cookbook
Once the initial draft of the cookbook is ready:

- Review in Colab: The review process for cookbooks is done in Colab. Reviewers will focus on:
  - Accuracy: Ensure that the code is correct, performs the expected tasks, and generates the intended results.
  - Clarity: Check that the explanations are clear, detailed, and easy to understand.
  - Structure: Ensure that the flow of the cookbook is logical and easy to follow, with a step-by-step approach.
  - Formatting: Verify that the formatting follows the template guidelines.

#### 3. Submitting the Cookbook
When the Colab cookbook is ready for integration:

- Download the Cookbook: Once the Colab notebook is finalized and reviewed, download the notebook as a .ipynb file and convert your cookbook from .ipynb to .mdx and add your cookbook file to the appropriate directory under `docs/cookbooks/`.
- Create a Pull Request: Open a pull request to add the cookbook to the docs folder of the repository.

#### 4. Principles to Follow
To ensure that the cookbook meets the highest standards, please keep the following principles in mind:

- High Quality: Every cookbook entry must be of high quality. This includes accurate code, well-written explanations, and comprehensive tests (if applicable).
- Reproducibility: Ensure that all code in the cookbook is reproducible. Any user following the steps should be able to get the same results by running the code on their own machine.
- Accessibility: Make sure the content is accessible to a wide range of users, from beginners to advanced users.

### Contributing to Code Reviews

This part outlines the guidelines and best practices for conducting code reviews.

#### Purpose of Code Reviews
- Maintain Code Quality: Ensure that the codebase remains clean, readable, and maintainable.
- Knowledge Sharing: Facilitate knowledge sharing among contributors.
- Bug Prevention: Catch potential bugs and issues before they are merged into the main branch.
- Consistency: Ensure consistency in style, design patterns, and architecture across the project.

#### Code Review Checklist
- Functionality
  - Correctness: Does the code perform the intended task? Are edge cases handled?
  - Testing: Is there sufficient test coverage? Do all tests pass?
  - Security: Are there any security vulnerabilities introduced by the change?
  - Performance: Does the code introduce any performance regressions?

- Code Quality
  - Readability: Is the code easy to read and understand? Is it well-commented where necessary?
  - Maintainability: Is the code structured in a way that makes future changes easy?
  - Style: Does the code follow the project's style guidelines? We use Ruff for format check and take [Google Python Style Guide](https://google.github.io/styleguide/pyguide.html) as reference.
  - Documentation: Are public methods, classes, and any complex logic well-documented?

### Guideline for Writing Docstrings

This guideline will help you write clear, concise, and structured docstrings.

#### 1. Use the Triple-Quoted String with `r"""` (Raw String)
Begin the docstring with `r"""` to indicate a raw docstring.

#### 2. Provide a Brief Class or Method Description
- Start with a concise summary of the purpose and functionality.
- Keep each line under `79` characters.

#### 3. Document Parameters in the Args Section
- Use an `Args`: section for documenting constructor or function parameters.
- Maintain the `79`-character limit for each line, and indent continuation lines by 4 spaces.

### Principles

#### Naming Principle: Avoid Abbreviations in Naming

- Abbreviations can lead to ambiguity, especially since variable names and code are directly used by agents.
- Use clear, descriptive names that convey meaning without requiring additional explanation.

Examples:
- Bad: msg_win_sz
- Good: message_window_size

#### Logging Principle: Use `logger` Instead of `print`

Avoid using `print` for output. Use Python's `logging` module (`logger`) to ensure consistent, configurable, and professional logging.

## Quick Start

To get started with CAMEL, follow these steps:

```sh
# Clone the repo
git clone <repository-url>

# Change directory into project directory
cd camel

# Install uv if you don't have it already
pip install uv

# Create a virtual environment and install dependencies
uv venv .venv --python=3.10

# Activate the virtual environment
# For macOS/Linux
source .venv/bin/activate
# For Windows
.venv\Scripts\activate

# Install CAMEL with all dependencies
uv pip install -e ".[all, dev, docs]"

# The following command installs a pre-commit hook
pre-commit install

# Run camel's pre-commit before push
pre-commit run --all-files

# Exit the virtual environment
deactivate
```

These commands will install all the necessary dependencies for running the package, examples, linting, formatting, tests, and coverage.

To verify that everything is set up correctly, run `pytest .`

## Common Actions

### Update dependencies

Whenever you add, update, or delete any dependencies in `pyproject.toml`, please run `uv lock` to synchronize the dependencies with the lock file.

### Coverage

To generate a report showing the current code coverage:

```bash
coverage erase
coverage run --source=. -m pytest .
coverage html
# Open htmlcov/index.html
```

### Tests

To run all tests:

```bash
pytest .
```

To quickly run only local isolated unit and integration tests:
```bash
pytest --fast-test-mode .
```

## Documentation

We use [Mintlify](https://mintlify.com/) for documentation.

We kindly request that you provide comprehensive documentation for all classes and methods.

### Build Documentation Locally

1. Install the Mintlify CLI:
   ```sh
   npm install -g mintlify
   ```

2. Run the Mintlify development server:
   ```sh
   mintlify dev
   ```

## Versioning and Release

CAMEL follows the [semver](https://semver.org/) versioning standard. As pre-1.0 software, even patch releases may contain non-backwards-compatible changes. Currently, the major version is 0, and the minor version is incremented.

## License

The source code of the CAMEL project is licensed under Apache 2.0. Your contributed code will be also licensed under Apache 2.0 by default. To add license to your code, you can run the `update_license.py` script:

```bash
python licenses/update_license.py . licenses/license_template.txt
```

This script will add licenses to all the `*.py` files or update the licenses if the existing licenses are not the same as `license_template.txt`.

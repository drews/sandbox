# sandbox

This is what GitHub likes to render on the repo page. Hello world!

## 🚀 One-Click Manim Playground (GitHub Codespaces)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://github.com/codespaces/new?hide_repo_select=true&ref=main&repo=REPLACE_WITH_NUMERIC_REPO_ID&devcontainer_path=.devcontainer%2Fdevcontainer.json&machine=basicLinux32gb)

<!-- Maintainer note: Replace REPLACE_WITH_NUMERIC_REPO_ID with the output of:
     gh api repos/OWNER/REPO --jq '.id'
     You need the GitHub CLI (gh) installed and authenticated for this to work.
-->

### Quickstart in Codespaces

Get started with Manim animations in your browser with zero local setup:

- **Click the badge above** to launch a new Codespace with Manim pre-installed
- **Wait 1-2 minutes** for the Codespace to build and open VS Code in your browser
- **Create a new Python file** (e.g., `my_animation.py`) with a Manim scene:
  ```python
  from manim import *

  class HelloManim(Scene):
      def construct(self):
          text = Text("Hello, Manim!")
          self.play(Write(text))
          self.wait()
  ```
- **Run your scene** with:
  ```bash
  manim -pql my_animation.py HelloManim
  ```
  - `-p` = preview the video when done
  - `-ql` = quick, low quality (faster renders for testing)
- **Experiment with Jupyter notebooks** by running `jupyter notebook --ip=0.0.0.0 --port=8888` for interactive development

The Codespace comes with all Manim dependencies, VS Code extensions for Python and Jupyter, and is ready to render animations right away!
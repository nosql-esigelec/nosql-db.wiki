```YAML
Tag:
  - properties:
      name: JavaScript
  - relationships:
      RECOMMENDS:
        - Template
Template:
  - properties:
      is_private: false
      template_url: 'https://github.com/TezRomacH/python-package-template'
      template_name: Python Package Template
      template_tree: ''
      template_tags: ["Python", "Package", "Best Practices", "Github Actions", "Black"]
      template_description: >-
        Project structure for your next Python package with state-of-the-art
        libraries and best development practices
      created_by: 653e4964f9e328a046420984
  - relationships:
      HAS_TAG:
        - Tag
Project:
  - properties:
      name: My Project
      description: This is my project.
      id: my_project
  - relationships:
      SELECTED:
        - Option
        - Template
Section:
  - properties:
      is_conditional: true
      name: Frameworks
      description: Choose the frameworks you are interested in.
      id: frameworks
      order: 4
  - relationships:
      HAS_QUESTION:
        - Question
Question:
  - properties:
      section_id: frameworks
      question_type: select
      statement: Which front-end framework are you interested in?
      is_first: false
      id: frontend_framework
      required: true
      order: 2
  - relationships:
      HAS_OPTION:
        - Option
Option:
  - properties:
      text: React
      is_default: true
      question_id: frontend_framework
      tags: ["JavaScript", "Component-based", "SPA"]
  - relationships:
      LEADS_TO:
        - Question
      HAS_TAG:
        - Tag
```
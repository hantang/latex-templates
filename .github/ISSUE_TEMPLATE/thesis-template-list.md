---
name: Template Recommendation
about: Recommend templates for theses, reports etc. in formats such as LaTeX and Typst / 推荐LaTeX、Typst等格式的学位论文、报告等模板 
title: "[TEMPLATE]"
labels: template
assignees: ''

---

## Template Recommendation / 推荐模板

- Template Description / 模板说明
  University name or `[Common Templates]`
- List of Templates / 模板列表
```json
[
{
  "genre": "", // Required
  "language": "", // Required
  "count": 0,
  "links": [
    "https://github.com/aa/bb", // Required
  ]
}
]
```

---

## Instructions 

> [!NOTE]
> Delete this section before submission
> 格式说明（提交时候删除此部分）

Example:
- Template Description:
  University (college / institute) name (in English and native name), 
  or `[Common Templates]` for for general use
- List of Templates
  ```json
  [
    {
      "genre": "thesis",
      "language": "tex",
      "count": 0,
      "links": [
        "https://github.com/aa/bb",
        "https://github.com/aa/cc",
        "https://github.com/xx/yy"
      ]
    },
    {
      "genre": "presentation",
      "language": "typst",
      "count": 0,
      "links": [
        "https://github.com/xx/zz"
      ]
    }
  ]
  ```

Field descriptions in `JSON`：
- `genre`:
  - `thesis`: thesis or dissertation
  - `presentation`: powerpoint or slides
  - `paper`: academic papers (including journal articles, conference papers, etc.)
  - `report`: such as thesis proposals, experimental reports, coursework assignments, competition templates, project applications, etc.
  - `resume`: Résumé (Curriculum Vitae)
  - `book`: books / booklet
  - `other`: other types, such as letters.
- `language`:
  - `tex`: Tex, LaTeX or LyX
  - `typst`: Typst
  - `markdown`: Markdown
  - `ms-word`: Microsoft Word
  - `powerpoint`: Microsoft Powerpoint
  - `other`: Others, e.g.: yaml, toml, etc.
- `links`: URL of Github repository (https://<owner>/<repo-name>), omit last `/` or `.git`
- `count`: Automatically updated; keep default value 0.

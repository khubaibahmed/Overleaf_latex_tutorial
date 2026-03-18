# A One-Hour LaTeX Tutorial for Beginners

This tutorial is designed in the spirit of Overleaf’s *Learn LaTeX in 30 minutes*, but expanded to fill a **one-hour hands-on session**. It starts with the smallest working document and grows it step by step into a short academic article containing a title, authors, abstract, sections, a subsection, citations, an equation, a table, and a figure.

The flow is intentionally incremental so that learners can compile after every step and see exactly what changed.

---

## 1. Learning goals for the session

By the end of this tutorial, students should be able to:

- understand the role of the preamble and document body;
- create a basic LaTeX document;
- add title, author, date, and abstract;
- organise content using sections and subsections;
- insert references from a `.bib` file and cite them;
- write equations;
- create a basic table;
- insert an image with a caption and label;
- align figures in different ways and understand common placement choices;
- write a slightly more advanced multi-line equation;
- finish the paper with a short conclusion section.

---

## 2. Suggested one-hour teaching plan

### 0–5 min: What LaTeX is
Explain that LaTeX is a **markup-based typesetting system** rather than a drag-and-drop editor. Emphasise that the user writes plain text with commands and LaTeX produces a professional PDF.

### 5–10 min: First working document
Create the smallest possible document and compile it.

### 10–15 min: Title block
Add title, author, date, and `\maketitle`.

### 15–25 min: Abstract and section structure
Add abstract, two sections, and one subsection.

### 25–35 min: Make the document two pages long
Add fuller text and show paragraph structure.

### 35–43 min: Bibliography and citations
Create a `.bib` file, cite five references, and compile correctly.

### 43–48 min: Equations
Insert inline and display mathematics.

### 48–54 min: Tables
Create a simple academic table.

### 54–60 min: Figures, alignment, and conclusion
Insert a figure, experiment with alignment choices, add a short conclusion, and summarise the workflow.

---

## 3. Step 1 — The smallest possible LaTeX document

Create a new file called `main.tex` with the following content:

```latex
\documentclass{article}

\begin{document}
This is my first LaTeX document.
\end{document}
```

### Explanation
- `\documentclass{article}` selects the article class.
- `\begin{document}` starts the visible content.
- `\end{document}` ends the document.

### Teaching point
This is the LaTeX equivalent of “Hello world”. It proves that the system is working.

---

## 4. Step 2 — Add a title and some text

Now extend the document:

```latex
\documentclass[12pt,a4paper]{article}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib}
\date{\today}

\begin{document}
\maketitle

This is my first structured LaTeX document. It already has a title,
author, and date.
\end{document}
```

### Explanation
- `12pt` makes the font slightly larger.
- `a4paper` is suitable for UK and European documents.
- `\maketitle` prints the title block.

### Teaching point
Everything before `\begin{document}` is called the **preamble**. That is where document settings and packages are loaded.

---

## 5. Step 3 — Add authors and an abstract

Now grow the document into a more academic format:

```latex
\documentclass[12pt,a4paper]{article}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
This short article introduces the basic structure of a LaTeX document for academic writing.
It demonstrates how to add a title, authors, abstract, sections, citations, equations,
tables, and figures in a step-by-step way.
\end{abstract}

This tutorial now looks more like a short academic paper.
\end{document}
```

### Explanation
- The abstract usually provides a concise overview of the document.
- `\\` forces a line break inside the author field.

### Teaching point
Students should compile here and notice that the document now resembles the start of a journal paper.

---

## 6. Step 4 — Add sections and a subsection

Next, introduce structure using headings:

```latex
\documentclass[12pt,a4paper]{article}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
This short article introduces the basic structure of a LaTeX document for academic writing.
It demonstrates how to add a title, authors, abstract, sections, citations, equations,
tables, and figures in a step-by-step way.
\end{abstract}

\section{Introduction}
LaTeX is widely used for academic and technical writing because it separates content from formatting.
This allows the writer to focus on structure, references, mathematics, and consistency.
It is especially helpful for journal papers, dissertations, reports, and conference submissions.

\section{Methodology}
This section explains how the example document is developed.
The workflow is incremental so that each new feature can be compiled and tested independently.

\subsection{Dataset}
For demonstration purposes, we assume that a small dataset of student performance indicators
has been collected. The dataset contains attendance, coursework marks, quiz scores, and final grades.
These values will later be used in examples of tables, citations, and figures.

\end{document}
```

### Explanation
- `\section{}` creates a major heading.
- `\subsection{}` creates a lower-level heading.

### Teaching point
This is where learners begin to see LaTeX as a tool for building structured academic work rather than just plain text.

---

## 7. Step 5 — Expand the text so the document reaches roughly two pages

To make the document look more realistic, add fuller text. The example below is long enough to move towards two pages in a normal `article` layout.

```latex
\documentclass[12pt,a4paper]{article}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
This short article introduces the basic structure of a LaTeX document for academic writing.
It demonstrates how to add a title, authors, abstract, sections, citations, equations,
tables, and figures in a step-by-step way. The tutorial is designed for a one-hour session
and mirrors the progressive style commonly used in introductory Overleaf materials.
\end{abstract}

\section{Introduction}
LaTeX is widely used for academic and technical writing because it separates content from formatting.
Instead of manually adjusting fonts, spacing, numbering, and references throughout a document,
the writer focuses on logical structure and meaning. This approach is particularly valuable when
a document contains equations, cross-references, bibliographies, tables, and figures.

A second advantage of LaTeX is consistency. In a longer report, chapter titles, captions,
references, and numbering schemes are applied automatically. This reduces editing effort and
helps maintain a professional appearance. For students, it also encourages a more disciplined
approach to writing because sections, labels, citations, and source files all have defined roles.

In practical terms, LaTeX is often used in journal papers, dissertations, technical reports,
research posters, and slides. Although it has a steeper initial learning curve than a typical
word processor, the long-term benefit is greater control over complex documents. Once learners
understand the basic workflow, they can reuse templates efficiently across many projects.

\section{Methodology}
This example uses a staged development process. Rather than starting from a large template,
the document is built feature by feature so that every addition can be understood in context.
This method is especially useful in teaching because each stage has a visible output after compilation.

The tutorial begins with a minimal document, then adds title information, an abstract,
and section structure. After that, more advanced features such as bibliographic citations,
mathematics, tables, and figures are introduced. This progression helps learners see that
LaTeX documents are modular and that even complex papers are built from a sequence of simple ideas.

\subsection{Dataset}
For demonstration purposes, assume that a small educational dataset has been collected from
an undergraduate module. Each record contains attendance percentage, coursework mark,
quiz average, and final module result. The data are fictional in this tutorial, but they
represent the type of tabular information often reported in academic writing.

This dataset context is useful because it allows examples to feel realistic while remaining simple.
A small dataset is easy to describe in a table, easy to summarise in prose, and easy to connect
with a figure later in the tutorial. It also provides a natural setting for demonstrating
cross-references, numerical notation, and interpretation.

\end{document}
```

### Teaching point
At this stage learners have a recognisable two-page mini-paper. This is a good point to pause and let them compare their PDF with the source code.

---

## 8. Step 6 — Add packages for references, mathematics, tables, and graphics

Now introduce packages in the preamble:

```latex
\documentclass[12pt,a4paper]{article}

\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{hyperref}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}
```

### Explanation
- `amsmath` improves maths support.
- `graphicx` enables image insertion.
- `booktabs` improves table quality.
- `hyperref` makes links and cross-references clickable.

### Optional note from your template
Your uploaded style setup also uses `upmath`, which is helpful when upright mathematical symbols are needed, such as `\umu` for upright micro or `\upartial` for an upright partial derivative. That is a useful advanced detail, but beginners do not need it in the first few steps.

---

## 9. Step 7 — Add a bibliography file and cite five references

Create a separate file called `references.bib`. A sample file is provided separately with this tutorial.

Then update `main.tex` as follows:

```latex
\documentclass[12pt,a4paper]{article}

\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{hyperref}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
This short article introduces the basic structure of a LaTeX document for academic writing.
It demonstrates how to add a title, authors, abstract, sections, citations, equations,
tables, and figures in a step-by-step way.
\end{abstract}

\section{Introduction}
LaTeX is widely used in academic writing because it supports structured documents and high-quality
typesetting. It is especially common in scientific publishing and technical communication \cite{lamport1994,mittelbach2004}.

Digital writing platforms have also made LaTeX more accessible to beginners and collaborative teams \cite{overleaf,goossens1997}.

\section{Methodology}
This tutorial follows an incremental approach in which a simple document is extended gradually.
Such staged learning is often helpful when teaching students how to manage technical writing tools \cite{kopka2003}.

\subsection{Dataset}
For demonstration purposes, we assume a small dataset containing attendance, coursework,
and final grades. This gives us a realistic context for examples of tables and figures.

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

### How to compile with bibliography
Depending on the editor, the bibliography may need multiple compilation passes. A common sequence is:

1. LaTeX
2. BibTeX
3. LaTeX
4. LaTeX

### Teaching point
Explain that the `.tex` file contains the **citation commands**, but the `.bib` file stores the **reference details**.

---

## 10. Step 8 — Add inline, display, and multi-line mathematics

Now insert equations inside the Methodology section. Start with a simple weighted score, then extend it to a more expressive example:

```latex
\section{Methodology}
To estimate final performance, we may define a simple weighted score.
Inline mathematics such as $x = y + z$ can appear inside a sentence.
A displayed equation can be written as

\begin{equation}
S = 0.4C + 0.2Q + 0.4A
\end{equation}

where $S$ is the overall score, $C$ is coursework, $Q$ is quiz performance,
and $A$ is attendance-based engagement.

A more advanced formulation can be typeset using the `align` environment:

\begin{align}
\hat{y} &= \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 \\
         &\quad + \beta_4 x_1x_2 + \varepsilon
\end{align}

Here, $\hat{y}$ is the predicted outcome, the $\beta_i$ terms are model coefficients,
and $\varepsilon$ is the residual error term.
```

### Explanation
- `$ ... $` is used for inline maths.
- `equation` is used for a numbered displayed equation.
- `align` is useful when an equation is long and should be broken across multiple aligned lines.
- The `&` symbol marks the alignment point, and `\\` starts a new line.

### Teaching point
This is a good place to explain that LaTeX is especially strong when equations become too complex for a normal word processor.

### Optional advanced note
If your class or package setup includes `upmath`, symbols such as `\umu` can be useful in scientific writing where upright units are preferred.

---

## 11. Step 9 — Add a simple table

Insert this table after the Dataset subsection:

```latex
\begin{table}[h]
\centering
\caption{Sample student dataset summary}
\label{tab:dataset}
\begin{tabular}{lccc}
\toprule
Student Group & Attendance (\%) & Coursework & Final Grade \\
\midrule
Group A & 88 & 72 & 74 \\
Group B & 81 & 68 & 69 \\
Group C & 93 & 79 & 82 \\
\bottomrule
\end{tabular}
\end{table}
```

Then refer to it in the text:

```latex
Table~\ref{tab:dataset} presents a small summary of the fictional dataset used in this tutorial.
```

### Explanation
- `\caption{}` adds a title.
- `\label{}` creates a reference target.
- `Table~\ref{...}` prints the correct table number.

### Teaching point
This is the ideal place to explain why manual numbering is a bad habit. LaTeX manages numbering automatically.

---

## 12. Step 10 — Add a figure and experiment with alignment

Place an image file such as `example-image-a` or your own image in the project folder. If learners do not yet have an image, Overleaf often supports demo images from example packages, or you can ask them to upload a simple PNG.

Start with a centred figure:

```latex
\begin{figure}[h]
\centering
\includegraphics[width=0.6\textwidth]{example-image-a}
\caption{A centred example figure}
\label{fig:example-centred}
\end{figure}
```

Then refer to it in the text:

```latex
Figure~\ref{fig:example-centred} shows a centred image with a caption and label.
```

You can also experiment with left and right alignment by using `\raggedright` or `\raggedleft` inside the figure environment:

```latex
\begin{figure}[h]
\raggedright
\includegraphics[width=0.45\textwidth]{example-image-a}
\caption{A left-aligned example figure}
\label{fig:left}
\end{figure}

\begin{figure}[h]
\raggedleft
\includegraphics[width=0.45\textwidth]{example-image-a}
\caption{A right-aligned example figure}
\label{fig:right}
\end{figure}
```

### Explanation
- `\includegraphics` is provided by the `graphicx` package.
- `width=0.6\textwidth` scales the image to 60% of the text width.
- `\centering`, `\raggedright`, and `\raggedleft` control horizontal alignment inside the figure environment.
- Figure placement options such as `[h]`, `[t]`, and `[b]` suggest where LaTeX may place the figure.

### Teaching point
Explain the workflow clearly: upload the image, insert the command, caption it, reference it, and try different alignment commands to see how the layout changes.

---

## 13. Step 11 — Add a short conclusion

Conclude the mini paper with a brief closing section:

```latex
\section{Conclusion}
This tutorial demonstrated how a LaTeX document can grow from a minimal file into a short academic paper.
By adding structure, citations, equations, tables, and figures step by step, learners can develop confidence
in both the syntax and the workflow. Once these core ideas are understood, more specialised templates become
much easier to approach.
```

### Teaching point
This is a useful moment to reinforce that academic writing should not stop abruptly after the last figure or table. A conclusion helps the document feel complete.

---

## 14. Step 12 — A complete version bringing everything together

Below is a full example that combines all the tutorial stages into one working file.

```latex
\documentclass[12pt,a4paper]{article}

\usepackage{amsmath}
\usepackage{graphicx}
\usepackage{booktabs}
\usepackage{hyperref}

\title{A Simple Introduction to Data-Driven Research}
\author{Ahmed Khubaib \\ Department of Computing \and Sarah Malik \\ School of Engineering}
\date{\today}

\begin{document}
\maketitle

\begin{abstract}
This short article introduces the basic structure of a LaTeX document for academic writing.
It demonstrates how to add a title, authors, abstract, sections, citations, equations,
tables, and figures in a step-by-step way. The tutorial is designed for a one-hour session
and mirrors the progressive style of introductory Overleaf learning materials.
\end{abstract}

\section{Introduction}
LaTeX is widely used in academic and technical writing because it supports structured documents,
consistent formatting, and professional typesetting. It is particularly valuable when documents
contain citations, mathematics, figures, and tables \cite{lamport1994,mittelbach2004}.

Online editors have also helped make LaTeX easier to learn and use collaboratively \cite{overleaf,goossens1997}.

\section{Methodology}
This tutorial follows an incremental approach in which a simple document is developed step by step.
Such staged learning is useful because each feature can be added, compiled, and checked independently \cite{kopka2003}.

Inline mathematics such as $x=y+z$ can be inserted inside normal text. A displayed equation is shown below:

\begin{equation}
S = 0.4C + 0.2Q + 0.4A
\end{equation}

where $S$ is the final score, $C$ is coursework, $Q$ is quiz performance, and $A$ is attendance.

A more advanced example can also be included:

\begin{align}
\hat{y} &= \beta_0 + \beta_1 x_1 + \beta_2 x_2 + \beta_3 x_3 \\
         &\quad + \beta_4 x_1x_2 + \varepsilon
\end{align}

This format is useful when an expression becomes too long for a single line.

\subsection{Dataset}
For demonstration purposes, we assume a small dataset containing attendance, coursework,
and final grades. Table~\ref{tab:dataset} summarises the fictional student groups used in this example.

\begin{table}[h]
\centering
\caption{Sample student dataset summary}
\label{tab:dataset}
\begin{tabular}{lccc}
\toprule
Student Group & Attendance (\%) & Coursework & Final Grade \\
\midrule
Group A & 88 & 72 & 74 \\
Group B & 81 & 68 & 69 \\
Group C & 93 & 79 & 82 \\
\bottomrule
\end{tabular}
\end{table}

Figure~\ref{fig:example} shows a centred image inserted into the document.

\begin{figure}[h]
\centering
\includegraphics[width=0.6\textwidth]{example-image-a}
\caption{A centred example figure included in the document}
\label{fig:example}
\end{figure}

A left-aligned alternative is shown in Figure~\ref{fig:left-example}.

\begin{figure}[h]
\raggedright
\includegraphics[width=0.45\textwidth]{example-image-a}
\caption{A left-aligned example figure}
\label{fig:left-example}
\end{figure}

\section{Conclusion}
This tutorial demonstrated how a LaTeX document can grow from a minimal file into a short academic paper.
By adding structure, citations, equations, tables, and figures step by step, learners can develop confidence
in both the syntax and the workflow. Once these core ideas are understood, more specialised templates become
much easier to approach.

\bibliographystyle{plain}
\bibliography{references}

\end{document}
```

---

## 15. Common beginner mistakes to mention in the tutorial

### Missing `\maketitle`
Students often define a title but forget to print it.

### Missing package for figures
Without `graphicx`, `\includegraphics` will not work.

### Citation key mismatch
If the `.bib` file uses `lamport1994` but the text cites `lamport`, the citation will fail.

### Not recompiling enough times
Bibliographies and cross-references usually need more than one compilation.

### Special characters
Characters such as `_`, `%`, and `&` have special meanings in LaTeX and may need escaping:
- `\_`
- `\%`
- `\&`

---

## 16. Final recap slide or closing summary

End the session by reinforcing the core workflow:

1. Start with a minimal document.
2. Add document metadata.
3. Structure the content using sections.
4. Keep references in a separate `.bib` file.
5. Add equations, tables, and figures with labels.
6. Compile regularly and fix errors one step at a time.

This progression helps learners understand that LaTeX documents are not written all at once. They are built gradually, tested frequently, and improved through structure.

---

## 17. Note on alignment with your uploaded template

Your uploaded `MCE_template.tex` is based on a much more specialised magazine template and includes class-specific commands such as custom title metadata, affiliations, and formatting rules. For a beginner tutorial, it is better to **start with the standard `article` class** and only later explain that publisher templates build on the same core ideas: preamble, title information, sections, references, figures, tables, and equations.

That makes the learning curve much smoother.

# DSA 405: Data Wrangling and Web Scraping (Spring 2027)

NC State Data Science and AI Academy · Section 601 · Online, asynchronous · Jan 11 to Apr 27, 2027 · Dr. Justice Darko

In industry, most of a data professional's week goes into getting data ready: finding it,
pulling it in, checking it, fixing it, and handing it on in a shape someone can trust.
This course trains exactly that. Every week you leave with a piece of work a data team
would actually use, and by April you will have a portfolio project that shows it.

Everything you need for the course lives in this repository. Moodle links point straight
to these files, so this is always the current version.

## Your week

A new week opens every Friday morning, and its work is due the following
**Thursday at 11:59 PM**. Each week moves the same way a small piece of work moves on a
data team:

- **Brief:** one recorded video, in three short parts, sets out the problem and the tools for it.
- **Build:** the lab. Part 1 counts toward participation; Part 2 is the graded assignment.
- **Review:** the weekly **Incident Review** on the Moodle forum, where we take apart a
  pipeline that went wrong and work out how to catch it next time.
- **Ship:** a step forward on your project.

## Where this shows up at work

| What you learn here | What it looks like on the job |
|---|---|
| Loading and profiling data | Sizing up a new extract before anyone builds a report on it |
| Cleaning and standardizing | Reconciling supplier, customer or product records spelled three different ways |
| Tidy data and reshaping | Turning a spreadsheet built for people into a table built for analysis |
| Combining sources | Joining systems that were never designed to meet, and catching the rows that get lost |
| Verification | Proving the numbers are right before a decision rests on them |
| Law and ethics of data | Knowing what you may collect, keep and share, and saying so in writing |
| Web scraping | Gathering public data that no one will hand you as a file |
| APIs and JSON | Pulling data from a service into a repeatable pipeline |
| Text extraction | Getting structure out of documents, logs and free text |

## Your toolkit

Three kinds of files live here, and each one opens a little differently.

- **Notebooks (`.ipynb`)** are where the hands-on work happens, and they run in Google
  Colab. The quickest route is the Moodle link, which drops you straight into the
  notebook. You can also open [Colab](https://colab.research.google.com), choose
  *File → Open notebook → GitHub* and paste the notebook's URL. Before you type anything,
  save a copy to your Drive, because changes made in the preview are not kept.
- **Datasets** stream into every lab over HTTPS, so there is nothing to download or
  install. Think of each one as a file a client has just sent over: it comes with known
  problems, and spotting them is part of the job. Start with
  [datasets/README.md](datasets/README.md). Every record is simulated, so no real
  business, school, permit holder or person appears anywhere in the data.
- **Handouts and rubrics (`.md`)** are written to be read right here on GitHub.

## Start here: Weeks 0 and 1

Your onboarding set. Work through it in this order and you will be set up before the
first lab arrives.

| Step | What it gives you |
|---|---|
| [Skills Self-Check](assignments/DSA405_SkillsSelfCheck_SP27.ipynb) | A 20-minute, ungraded check of where you stand; you share the result in A1 |
| [The Bridge: Python Essentials](assignments/DSA405_Bridge_PythonEssentials_SP27.ipynb) | The Python this course actually uses, and nothing more |
| [Reading Python translation sheet](assignments/DSA405_Bridge_ReadingPython.md) | A side-by-side guide if your background is R, SQL or Excel |
| [A1: About Me](assignments/DSA405_A1_AboutMe_SP27.ipynb) | Due Thu Jan 21, 11:59 PM |
| [P0: Workspace](assignments/projects/DSA405_P0_Workspace_SP27.md) | Due Thu Jan 21, 11:59 PM |
| [P1: Framing a Data Problem](assignments/projects/DSA405_P1_FramingADataProblem_SP27.md) | Due Thu Jan 28, 11:59 PM |
| [Lab Rubric](course/DSA405_LabRubric_SP27.md) | The four standards every lab from A1 to A11 is graded against |
| [Project Rubrics](course/DSA405_ProjectRubrics_SP27.md) | How P1 to P4, Bench Checks and the recorded final presentation are judged |
| [datasets/](datasets/) | The seven datasets you will work with all term, starting with P0 |

New labs and assignments land here by the Friday their week opens.

## Delivering your work

On a data team, work only counts once it reaches the right place under a name others can
find. Here that place is Moodle, and the name is
`DSA405_601_SP27_[A#|P#]_[yourUnityID]`. GitHub is used for one deliverable only: the
`dsa405-project` repository you create in P0, which becomes the home of your portfolio
project.

## When something breaks

A dead link, a notebook that won't open or a dataset URL that errors is worth reporting
straight away. Post it in the Setup Help forum on Moodle, just as you would raise a
broken pipeline at work, instead of working around it.

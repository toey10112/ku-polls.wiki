# Iteration 1 Plan
## Goal

A working web app that displays poll questions, visitors can select a poll question and choose the answer. 
The application can collect data and can display them.

## Features

1. Display a list of current poll questions.
2. Poll questions and choices can be saved to a database
3. Polls can set the start time for receiving questionnaires and closing time for questionnaires and are not shown before the starting date.
4. The visitors can select a choice to submit a vote, and their vote is recorded.
5. After voting, The visitors can see the total votes for each choice on a poll question.
6. Poll questions can only create by admin

## Tasks


1. Create a task board on Github for this iteration, and enter tasks.
2. Create a polls application with `Question` and `Choice` model classes (Tutorial part 2).
3. Design the UI and navigation.  We need:
   - home page (index) displays a list of poll questions with links to each question
   - question detail page displays poll question and list of choices with a way of selecting a choice
   - results page displays vote totals for a particular question, with navigation links
4. Implement the view for home page and start of question detail page (Tutorial part 3)
5. Implement a web form for question detail page, and back-end to handle the form submission and record a vote (Tutorial part 4)
6. Write Unit Tests (Tutorial part 5)
   - test that question is not displayed before starting date (`pub_date`)
   - test that question is displayed after the `pub_date`
   - test that index page displays correctly even if no poll questions available
   - test that "votes" are counted correctly - this is not in the tutorial
7. Add CSS styling (Tutorial part 6)
8. Add at least 2 interesting questions to the application.
   - Delete "what's up" question.

## Acceptance Criteria
1. Application runs, displays list of current poll questions, allows voting on a question, shows vote totals for each answer to a question.
2. Application passes all unit tests.
3. All navigation links work correctly.
4. Application has some CSS styling and text is easy to read.
5. Application has at least 2 interesting questions. No dumb questions like "What's up?", "How do you feel?".
6. All code committed to Github on `iteration1` branch and merged into `master`.

## Retrospective 

to be added.
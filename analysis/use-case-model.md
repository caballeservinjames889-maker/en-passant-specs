# Use Case Model

TITLE: Development of a Web-based En Passant Atlas: a visual chess-learning journal using Next.js for beginner players and school chess clubs
TEAM: To confirm before launch

## Diagram

```
# Use case diagram

## Use cases
A. Authenticate learner
    a. Show authentication error
B. Manage editor access
C. Discover lessons
D. Practice position
    b. Show practice error
E. Save lesson to journal
    c. Show save error
F. Manage journal entries
    d. Show journal error
G. Publish lessons
    e. Show publishing error
H. Remove content
I. Request account and data deletion
    f. Show deletion error

## Actors
1. Learner
2. Administrator
3. Visitor
4. Content Editor
5. Google Authentication Service

## Generalizations

## Communications
1 -> {A, E, F, I}
2 -> {B, H}
3 -> {C, D}
4 -> {G}
A <- 5

## Relationships
A -> a
D -> b
E -> c
F -> d
G -> e
I -> f

## Specifications
A:
- pre-condition: The learner has a Google account.
- post-condition: The learner is signed in or securely signed out.
- exception: If Google authentication fails, then show an error on the authentication page.
B:
- pre-condition: The administrator is authorized to manage editor access.
- post-condition: Trusted content editor access and publishing permissions reflect the administrator's changes.
- exception: If an access change cannot be saved, then show an error on the editor access page.
C:
- pre-condition: Published lessons are available.
- post-condition: The visitor can view matching published lessons.
- exception: If lessons cannot be loaded, then show an error on the lesson discovery page.
D:
- pre-condition: The user has opened a lesson with a chess position.
- post-condition: The user has explored moves and can view the intended solution or line.
- exception: If a move or solution cannot be processed, then show an error on the lesson board.
E:
- pre-condition: The learner is signed in and has opened a published lesson.
- post-condition: The lesson is saved in the learner's private journal with the optional note.
- exception: If the lesson cannot be saved, then show an error on the journal page.
F:
- pre-condition: The learner is signed in.
- post-condition: The learner's requested journal entry changes are saved and remain private.
- exception: If a journal entry cannot be loaded or changed, then show an error on the journal page.
G:
- pre-condition: The content editor has trusted publishing access.
- post-condition: The lesson is saved as a draft or published, and visitors see only published lessons.
- exception: If a lesson cannot be saved or published, then show an error on the lesson editor.
H:
- pre-condition: The administrator is authorized to remove content.
- post-condition: The selected incorrect or harmful published content is removed.
- exception: If content cannot be removed, then show an error on the content management page.
I:
- pre-condition: The learner is signed in.
- post-condition: The learner's account deletion request is recorded for processing.
- exception: If the request cannot be recorded, then show an error on the account page.

## Basic flow
A:
1. The learner chooses Google sign-in. -> The system sends the learner to Google Authentication Service.
2. The learner completes authentication with Google Authentication Service. -> The system creates the learner's signed-in session.
3. The learner chooses sign out. -> The system ends the learner's session.
a:
1. Google Authentication Service reports an authentication failure. -> The system shows an error on the authentication page.
B:
1. The administrator opens editor access management. -> The system shows current trusted editor access.
2. The administrator grants or removes editor access and publishing permissions. -> The system saves the access changes.
C:
1. The visitor opens lesson discovery. -> The system shows published lessons.
2. The visitor searches the collection. -> The system shows matching published lessons.
D:
1. The visitor selects a lesson position. -> The system shows the interactive chess board.
2. The visitor makes or undoes moves. -> The system updates the board position.
3. The visitor requests the intended solution or line. -> The system reveals it.
b:
1. A move or solution cannot be processed. -> The system shows an error on the lesson board.
E:
1. The learner opens a published lesson and chooses to save it. -> The system offers an optional note.
2. The learner enters an optional note and confirms saving. -> The system saves the lesson and note to the private journal.
c:
1. The lesson cannot be saved. -> The system shows an error on the journal page.
F:
1. The learner opens the personal journal. -> The system lists the learner's entries.
2. The learner reopens, edits, or deletes an entry or note. -> The system shows the selected entry and available changes.
3. The learner confirms an edit or deletion. -> The system saves the change to the learner's private journal.
d:
1. A journal entry cannot be loaded or changed. -> The system shows an error on the journal page.
G:
1. The content editor opens lesson management. -> The system shows available lesson drafts.
2. The content editor creates or edits a lesson. -> The system saves the lesson as a draft.
3. The content editor publishes a lesson. -> The system makes it available to visitors as a published lesson.
e:
1. A lesson cannot be saved or published. -> The system shows an error on the lesson editor.
H:
1. The administrator opens content management. -> The system shows published lessons.
2. The administrator selects incorrect or harmful content for removal. -> The system removes the selected content.
I:
1. The learner opens account settings and requests account deletion. -> The system records the account and journal data deletion request.
f:
1. The deletion request cannot be recorded. -> The system shows an error on the account page.
```

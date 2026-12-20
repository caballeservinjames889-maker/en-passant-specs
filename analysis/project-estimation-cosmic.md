# Project Estimation (COSMIC)

TITLE: Development of a Web-based En Passant Atlas: a visual chess-learning journal using Next.js for beginner players and school chess clubs
TEAM: To confirm before launch

## Estimate

```
# Project Estimation (Target)
En Passant Atlas

## Data List
Data Group
Accounts
Platform Roles
Lessons
Journal Entries

## Process List
Process,Functional Process,Layer,Trigger,User
Authenticate learner,Start Google sign-in,Front-end (Web),Learner chooses Google sign-in,Learner
Authenticate learner,Complete Google sign-in,Back-end,Google Authentication Service returns successful authentication,Google Authentication Service
Authenticate learner,Sign out,Back-end,Learner chooses sign out,Learner
Authenticate learner: Show authentication error,Display authentication error,Front-end (Web),Google Authentication Service reports an authentication failure,Google Authentication Service
Manage editor access,View editor access,Back-end,Administrator opens editor access management,Administrator
Manage editor access,Grant editor access,Back-end,Administrator grants editor access and publishing permissions,Administrator
Manage editor access,Remove editor access,Back-end,Administrator removes editor access and publishing permissions,Administrator
Discover lessons,Browse published lessons,Back-end,Visitor opens lesson discovery,Visitor
Discover lessons,Search published lessons,Back-end,Visitor submits a lesson search,Visitor
Practice position,Open lesson position,Back-end,Visitor selects a lesson position,Visitor
Practice position,Make a move,Front-end (Web),Visitor makes a move,Visitor
Practice position,Undo a move,Front-end (Web),Visitor undoes a move,Visitor
Practice position,Reveal intended solution,Front-end (Web),Visitor requests the intended solution or line,Visitor
Practice position: Show practice error,Display practice error,Front-end (Web),A move or solution cannot be processed,Visitor
Save lesson to journal,Offer optional note,Front-end (Web),Learner chooses to save a published lesson,Learner
Save lesson to journal,Save lesson with optional note,Back-end,Learner confirms saving the lesson with an optional note,Learner
Save lesson to journal: Show save error,Display save error,Front-end (Web),The lesson cannot be saved,Learner
Manage journal entries,List journal entries,Back-end,Learner opens the personal journal,Learner
Manage journal entries,Reopen journal entry,Back-end,Learner selects an entry to reopen,Learner
Manage journal entries,Edit journal entry,Back-end,Learner submits an entry or note edit,Learner
Manage journal entries,Delete journal entry,Back-end,Learner confirms deletion of an entry or note,Learner
Manage journal entries: Show journal error,Display journal error,Front-end (Web),A journal entry cannot be loaded or changed,Learner
Publish lessons,View lesson drafts,Back-end,Content Editor opens lesson management,Content Editor
Publish lessons,Create lesson draft,Back-end,Content Editor creates a lesson draft,Content Editor
Publish lessons,Edit lesson draft,Back-end,Content Editor submits lesson changes,Content Editor
Publish lessons,Publish lesson,Back-end,Content Editor publishes a lesson,Content Editor
Publish lessons: Show publishing error,Display publishing error,Front-end (Web),A lesson cannot be saved or published,Content Editor
Remove content,View published content,Back-end,Administrator opens content management,Administrator
Remove content,Remove published content,Back-end,Administrator selects published content for removal,Administrator
Request account and data deletion,Submit deletion request,Back-end,Learner submits an account and data deletion request,Learner
Request account and data deletion: Show deletion error,Display deletion request error,Front-end (Web),The deletion request cannot be recorded,Learner

## Movement List
Process,Functional Process,Movement,Data Group
Authenticate learner,Start Google sign-in,Entry,Accounts
Authenticate learner,Start Google sign-in,Exit,Accounts
Authenticate learner,Complete Google sign-in,Entry,Accounts
Authenticate learner,Complete Google sign-in,Read,Accounts
Authenticate learner,Complete Google sign-in,Exit,Accounts
Authenticate learner,Sign out,Entry,Accounts
Authenticate learner,Sign out,Exit,Accounts
Authenticate learner: Show authentication error,Display authentication error,Entry,Accounts
Authenticate learner: Show authentication error,Display authentication error,Exit,Accounts
Manage editor access,View editor access,Entry,Platform Roles
Manage editor access,View editor access,Read,Platform Roles
Manage editor access,View editor access,Exit,Platform Roles
Manage editor access,Grant editor access,Entry,Platform Roles
Manage editor access,Grant editor access,Read,Platform Roles
Manage editor access,Grant editor access,Write,Platform Roles
Manage editor access,Grant editor access,Exit,Platform Roles
Manage editor access,Remove editor access,Entry,Platform Roles
Manage editor access,Remove editor access,Read,Platform Roles
Manage editor access,Remove editor access,Write,Platform Roles
Manage editor access,Remove editor access,Exit,Platform Roles
Discover lessons,Browse published lessons,Entry,Lessons
Discover lessons,Browse published lessons,Read,Lessons
Discover lessons,Browse published lessons,Exit,Lessons
Discover lessons,Search published lessons,Entry,Lessons
Discover lessons,Search published lessons,Read,Lessons
Discover lessons,Search published lessons,Exit,Lessons
Practice position,Open lesson position,Entry,Lessons
Practice position,Open lesson position,Read,Lessons
Practice position,Open lesson position,Exit,Lessons
Practice position,Make a move,Entry,Lessons
Practice position,Make a move,Exit,Lessons
Practice position,Undo a move,Entry,Lessons
Practice position,Undo a move,Exit,Lessons
Practice position,Reveal intended solution,Entry,Lessons
Practice position,Reveal intended solution,Exit,Lessons
Practice position: Show practice error,Display practice error,Entry,Lessons
Practice position: Show practice error,Display practice error,Exit,Lessons
Save lesson to journal,Offer optional note,Entry,Journal Entries
Save lesson to journal,Offer optional note,Exit,Journal Entries
Save lesson to journal,Save lesson with optional note,Entry,Journal Entries
Save lesson to journal,Save lesson with optional note,Read,Lessons
Save lesson to journal,Save lesson with optional note,Write,Journal Entries
Save lesson to journal,Save lesson with optional note,Exit,Journal Entries
Save lesson to journal: Show save error,Display save error,Entry,Journal Entries
Save lesson to journal: Show save error,Display save error,Exit,Journal Entries
Manage journal entries,List journal entries,Entry,Journal Entries
Manage journal entries,List journal entries,Read,Journal Entries
Manage journal entries,List journal entries,Exit,Journal Entries
Manage journal entries,Reopen journal entry,Entry,Journal Entries
Manage journal entries,Reopen journal entry,Read,Journal Entries
Manage journal entries,Reopen journal entry,Exit,Journal Entries
Manage journal entries,Edit journal entry,Entry,Journal Entries
Manage journal entries,Edit journal entry,Read,Journal Entries
Manage journal entries,Edit journal entry,Write,Journal Entries
Manage journal entries,Edit journal entry,Exit,Journal Entries
Manage journal entries,Delete journal entry,Entry,Journal Entries
Manage journal entries,Delete journal entry,Read,Journal Entries
Manage journal entries,Delete journal entry,Write,Journal Entries
Manage journal entries,Delete journal entry,Exit,Journal Entries
Manage journal entries: Show journal error,Display journal error,Entry,Journal Entries
Manage journal entries: Show journal error,Display journal error,Exit,Journal Entries
Publish lessons,View lesson drafts,Entry,Lessons
Publish lessons,View lesson drafts,Read,Lessons
Publish lessons,View lesson drafts,Exit,Lessons
Publish lessons,Create lesson draft,Entry,Lessons
Publish lessons,Create lesson draft,Write,Lessons
Publish lessons,Create lesson draft,Exit,Lessons
Publish lessons,Edit lesson draft,Entry,Lessons
Publish lessons,Edit lesson draft,Read,Lessons
Publish lessons,Edit lesson draft,Write,Lessons
Publish lessons,Edit lesson draft,Exit,Lessons
Publish lessons,Publish lesson,Entry,Lessons
Publish lessons,Publish lesson,Read,Lessons
Publish lessons,Publish lesson,Write,Lessons
Publish lessons,Publish lesson,Exit,Lessons
Publish lessons: Show publishing error,Display publishing error,Entry,Lessons
Publish lessons: Show publishing error,Display publishing error,Exit,Lessons
Remove content,View published content,Entry,Lessons
Remove content,View published content,Read,Lessons
Remove content,View published content,Exit,Lessons
Remove content,Remove published content,Entry,Lessons
Remove content,Remove published content,Read,Lessons
Remove content,Remove published content,Write,Lessons
Remove content,Remove published content,Exit,Lessons
Request account and data deletion,Submit deletion request,Entry,Accounts
Request account and data deletion,Submit deletion request,Entry,Journal Entries
Request account and data deletion,Submit deletion request,Exit,Accounts
Request account and data deletion: Show deletion error,Display deletion request error,Entry,Accounts
Request account and data deletion: Show deletion error,Display deletion request error,Exit,Accounts
```

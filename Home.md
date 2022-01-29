Welcome to the Blog wiki! Here I describe current state and a roadmap for this project.

#### Before 2021 (Some things were redone, some were implemented in 2021, at the moment of writing wiki I do not remember and too lazy to check it)
+ Auth system ✅
+ Posts ✅
+ Comments ✅
+ Profile page ✅
+ API ✅
+ API token auth system✅
+ Docker✅
+ Postgres ✅

#### 2021 (Some things were implemented in 2022, which is not according to original plan)

+ Api documentation ✅
+ Tests, CI / CD ✅❌
+ Use mixins and rewrite some code ✅
+ 404 page and other error pages ✅

#### 2022

+ Moderation with admin panel ✅
+ Users' endpoint to api ✅
+ Internationalisation ✅
+ Ability to respond to comments (present in the api, but in the web) ✅
+ Division into dev and production branches ✅
+ Encryption (lets encrypt) ❌
+ Upload to heroku or github pages, maybe host on raspberry pi ✅
+ Login / registration via telegram, google account ❌
+ Rating in posts and comments ❌
+ Save post ❌
+ Sort by popular feature ❌
+ Markdown support to posts ❌
+ Comments history section to profile ❌
+ DMs ❌

Dropped

+ Nginx (since now site is on Heroku host)
+ Make confirmation of registration by email

Current problems

+ On host images does not upload, read more in README.md
+ Cannot reply to a reply, since Jinja does not support nested blocks
+ Design, no AJAX and other consequences of no-JS web development
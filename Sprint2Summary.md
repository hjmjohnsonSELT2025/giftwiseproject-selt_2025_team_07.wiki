Sprint 2 delivered 19 user stories. We transformed GiftWise from a basic planner into a more intelligent assistant by adding a guided chatbot that can answer questions about events, recipients, budgets, and navigation. We expanded gifting workflows with wishlist and gift backlog features, improved AI gift recommendation behavior with caching and de-duplication, and enhanced event and profile pages. The full data model and migrations for GiftWise were completed, and the authentication system was strengthened with forgot/reset password and Google login support. We also fixed key UI issues (duplicate messages, missing required-field indicators) and extended SimpleCov-based code coverage so new functionality remains well-tested and production-ready.

**User stories:**

* Wishlist Creation : Manikanta
* Implement Guided Chatbot Conversation Logic : Akshith
* Backlog of Gift Ideas : Sanjana
* Forgot/Reset Password : Yashwanth
* AI Gift Recommendations : Manikanta
* Issue: Duplicate Error Message Displayed on Login Page : Sanjana
* Cache Gift Suggestions : Manikanta
* Log Gifts Already Given to a Recipient : Sanjana
* Add Third-Party Login with Google : Yashwanth
* Event Details Page : Manikanta
* Mandatory form fields are missing red asterisk indicators in the UI : Sanjana
* Gift backlog : Sanjana
* Implement Chatbot Icon and Chat Window UI : Akshith
* UI/UX & Profile Management Updates : Manikanta
* Avoid Duplicate AI Suggestions : Manikanta
* AI Gift Library + No-Duplicate Regeneration + Auth Redirect Fix : Manikanta
* Logout : Yashwanth
* Add Complete Data Model and Database Migrations for GiftWise : Sanjana
* Modified missed asterisk for all required fields Issue #53 : Sanjana
* Code Coverage Setup – Sprint 2 : All team members. We made to reach 89% coverage in this sprint.

**Challenges faced and Collaboration Summary**

In this sprint we had to coordinate changes across chatbot logic, AI suggestions, authentication, and database schema at the same time, which increased the risk of regressions. We ran into a few issues around UI behavior (duplicate errors, required-field indicators) and had to carefully align the new data model with existing features. These were resolved through regular branch-based development, code reviews, and pair programming on shared areas like the chatbot and coverage setup. As in Sprint 1, collaboration and communication helped keep merges manageable and ensured new features integrated cleanly into the existing GiftWise application.

**Date:** Feb 26th, 2026 @ 5pm EST 
**Meeting Length:** 1hr

**Work Completed**: Finalized the ER diagram and wrote the SQL CREATE TABLE scripts. Set up the Node.js server environment.

**Decisions Made:** Chose to use ENUM types for the "Semester" and "Status" fields in the database to strictly control inputs. Structured the Node.js backend with separate /routes and /controllers folders.

**Blockers/Resolutions:** Needed to determine how to handle deleting a user or a term. Resolved this by adding ON DELETE CASCADE to our SQL foreign keys so records are automatically cleaned up.
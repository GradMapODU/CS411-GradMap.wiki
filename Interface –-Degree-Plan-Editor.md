## Interface – Degree Plan Editor (GradPlans)
 
**Authors:** Ivan G.
 
This page describes the interface where students build and modify their degree plans.
 
**Page Elements:**
- Main plan area showing the current and upcoming semester plans, each displaying semester label, selected courses, total credit hours, and a plan status badge
- Future GradPlans mini-grid for plans further out
- Sticky right-hand sidebar with Degree Requirements broken into sections: General Education, Major Core, Electives, Interdisciplinary Requirements, and Capstone Project
- Advisor Notes section in the sidebar showing feedback posted by the advisor
- Per-plan actions: Add Course, Remove Course, Submit for Advisor Review, Clear Plan

**Behavior:**
Plan data is updated in real time after any modification. Before saving, the system validates constraints such as prerequisite completion and credit limits, surfacing validation messages inline. Submitting a plan changes its status to Pending and queues it in the advisor's review list.
 
**Navigation:**
Accessed from the student sidebar menu while logged in as a student.


<img width="1060" height="2696" alt="GradPlans" src="https://github.com/user-attachments/assets/b2bb8569-b218-4244-a1dd-5b1d8c8fbcb4" />

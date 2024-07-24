| Week | Topic | Learning Objectives | Key Resources |
|-------|-------|--------------------|-------------|
| 7 | Active Record Associations | <ul><li>Build a simple Rails application, without scaffolding</li><li>Implement one to many and many to many associations</li><li>Implement basic access control</li><li>Practice modifying routes, controllers, models, and views</li><li>Understand adding association methods to models</li><li>Practice use of the Rails console for CRUD operations</li></ul> | Lesson Materials - See Coding Assignment<br/><br/>[Coding Assignment](https://github.com/Code-the-Dream-School/R7-forum/blob/main/lessons/Assignment-7_1-Active-Record-Associations.md) |

# Overview

  * Introduction
    * Understanding associations in databases using Active Record ORM.
    * One-to-many association between forums and posts.
    * Many-to-many-through association between users and forums using a join table (subscriptions).
    * One-to-many association between users and posts.
  * Step 1: Adjustments to Appearance
    * Add a navigation bar.
    * Set the default page to forums view.
    * Modify application_controller.rb to set the current user.
    * Add basic CSS for navigation bar styling.
    * Update application.html.erb to include the navigation bar.
  * Step 2: Creating the Models
    * Generate Post and Subscription models.
    * Update models with appropriate associations.
    * Create sample records using Rails console to understand associations.
  * Step 3: Creating Routes and the Post Controller
    * Update routes to include posts and subscriptions.
    * Generate the posts controller and add methods for CRUD operations.
    * Implement access control and instance variable setting in the posts controller.
  * Step 4: Posts Views
    * Create views for showing, creating, and editing posts.
    * Use partials for common elements like post display and form.
    * Update forums show view to display posts and add a link for creating new posts.
    * Override Rails default URL behavior for form submission.
  * Checking for Understanding
    * Answer questions in lesson7-questions-txt.
  * Submitting Your Work
    * Commit and push changes to GitHub.
    * Create a pull request and submit the link.

# Assignment Rubric

1. **Branch Setup**
   - [ ] Create a new branch `lesson7_1` from `lesson6`

2. **Step 1: Adjustments to Appearance**
   - [ ] Add `root 'forums#index'` to `config/routes.rb`
   - [ ] Verify default page change to forums view
   - [ ] Modify `app/controllers/application_controller.rb` for user session handling
   - [ ] Remove duplicate code from `app/controllers/user.rb`
   - [ ] Add styling to `app/assets/stylesheets/application.css`
   - [ ] Add navigation bar to `app/views/layouts/application.html.erb`
   
3. **Step 2: Creating the Models**
   - [ ] Generate models for `post` and `subscription`
   - [ ] Run `bin/rails db:migrate`
   - [ ] Update model files (`forum.rb`, `post.rb`, `subscription.rb`, `user.rb`) with associations
   - [ ] Test model associations in Rails console

4. **Step 3: Creating Routes and the Post Controller**
   - [ ] Define routes in `config/routes.rb`
   - [ ] Generate posts controller with actions
   - [ ] Add `before_action` callbacks in posts controller
   - [ ] Implement controller methods (`create`, `new`, `edit`, `show`, `update`, `destroy`)

5. **Step 4: Posts Views**
   - [ ] Create `_post.html.erb` partial
   - [ ] Implement `show.html.erb` for posts
   - [ ] Create `_form.html.erb` partial for post forms
   - [ ] Implement `new.html.erb` and `edit.html.erb` for posts
   - [ ] Update `app/views/forums/show.html.erb` to display posts and add new post link

6. **Testing and Error Handling**
   - [ ] Test CRUD operations for posts
   - [ ] Override form URL in `_form.html.erb` for nested routes
   - [ ] Verify all functionalities work correctly

7. **Checking for Understanding**
   - [ ] Answer questions in `lesson7-questions.txt`

8. **Submitting Your Work**
   - [ ] Add and commit changes to `lesson7_1` branch
   - [ ] Push `lesson7_1` branch to GitHub
   - [ ] Create pull request
   - [ ] Submit link to the pull request in the homework submission form

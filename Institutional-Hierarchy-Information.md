### We have decided to disable the institution hierarchy functionality temporarily. See [below](Institutional-hierarchy-information#More-on-why-we-disabled-institution-hierarchy) for more information.

There are still some issues we need to work out, especially related to typical use cases surrounding institution hierarchies. We recognize that you will still want to create granular customizations and provide different resources to different groups within your institution. We have created instructions below for two examples:

### Example 1: Adding discipline-specific help to an NSF BIO template

Relevant help text: [Customizing a template](template-customization#customizing-a-template)

* Select DMP Templates in the navigation bar
* Locate the NSF-BIO template in the list
* Hover over the template name and click Customize
  * The template name will default to “NSF-BIO: Biological Sciences (2013- ) for [your institution]”
  * Change the review settings if needed
  * Click Save
* Add template-level resources as needed [(help text)](template-customization#template-level-resources)
* Add requirement-level resources as needed [(help text)](template-customization#question-level-resources)

### Example 2: The biology subject librarian wants to edit/add resources to the template customized above.

Relevant help text: [Add or edit administrator roles](Institution-Profile-Customization#add-or-edit-user-roles)

Administrators cannot be given roles at the template level. All permission is granted at the **institution** level. Your biology subject librarian can be assigned the role of “resource editor”, but s/he will be able to edit resources for all templates across the institution.


***

### More on why we disabled institution hierarchy

First and foremost, this functionality is not for everyone. It’s a fairly advanced feature based on use cases provided by the Smithsonian Institution. **Generally:** It’s easy to make mistakes, complicate things, and potentially make things more confusing for users from your institution. 

**Advantages:**
* You can have separate logins for different groups within your institution. Shibboleth authentication can be configured at the child-institution level.
* You can prevent users who log into a child institution from seeing (1) other child institution templates, and (2) parent institution templates.

**Disadvantages:**
* Users (administrator, plan creator, anyone) can only be part of ONE institution, whether it’s a parent or child institution. That means you can’t be part of “Stanford University” AND part of “Stanford University Biology Department”. 
* Customizations, templates, and resources, are also only part of ONE institution, whether it’s a parent or child institution. As a member of Stanford Biology, you will NOT see customizations created by Stanford University.
* You cannot delete child institutions. If you have created a child institution in error, contact [uc3@ucop.edu](mailto:uc3@ucop.edu).
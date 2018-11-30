In order to restrict roles to the respective Activity Types, navigate to your CMS's permissions page, or Administer > Users and Permissions > Permissions (Access Control), then click on the link for Access Control for Drupal/WordPress/Joomla/Backdrop. 

You will see a list of activities, each having view/add/edit/delete permissions. Use the check boxes on the right to enable/disable permissions for the respective roles.

![image](https://raw.githubusercontent.com/JMAConsulting/biz.jmaconsulting.activitytypeacl/master/images/actperms.png)

**No roles have any permissions for any activities by default**

1. To restrict an individual to only viewing activity results in searches, reports, activities on the contact summary tab and the dashboard, the role must have the **view activities of type [Activity Type]** permission enabled.

2. To restrict an individual to creating only certain activities of a particular type, the role must have the **add activities of type [Activity Type]** permission enabled.

3. To restrict an individual to editing only certain activities of a particular type, the role must have the **edit activities of type [Activity Type]** permission enabled.

4. To restrict an individual to deleting only certain activities of a particular type, the role must have the **delete activities of type [Activity Type]** permission enabled.
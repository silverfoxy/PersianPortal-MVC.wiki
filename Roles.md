Roles are based on IdentityRole class from ASP.net Identity. Title field is added as Role class which inherits from IdentityRole.
Title field contains persian representation of the Role.
"Administrator".Title = "مدیر سایت"

# User To Role Assignment
Use the following query:
<br />
SELECT AspNetUsers.UserName, AspNetRoles.Name AS 'Role', AspNetRoles.Title<br />
	<span style=padding-left:20px;">FROM AspNetRoles JOIN</span> <br />
		<span style=padding-left:50px;">AspNetUserRoles ON AspNetRoles.Id = AspNetUserRoles.RoleId JOIN</span><br />
		<span style=padding-left:50px;">AspNetUsers ON AspNetUserRoles.UserId = AspNetUsers.Id</span><br />
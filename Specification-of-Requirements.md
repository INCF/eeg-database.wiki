<h1 dir="ltr" style="margin-top:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">1. </span><span style="font-family:times new roman,serif;">Introduction</span></h1>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">1.1</span><span style="font-family:times new roman,serif;"> Subject of Specification</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">This specification describes requirements of EEG/ERP Portal that is a web-based application serving for storing and managing EEG/ERP experiments and data.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">1.2 </span><span style="font-family:times new roman,serif;">The Target Audience</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">This specification is intended to developers and testers of EEG/ERP Portal.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">1.3</span><span style="font-family:times new roman,serif;"> Project Scope</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">EEG/ERP Portal enables community researchers to store, update, download and search data and metadata from EEG/ERP experiments. The system is developed as a standalone product; the database access is available through a web interface. The EEG/ERP Portal is mainly used for scientific purpose.</span></span></p>
<h1 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">2.</span><span style="font-family:times new roman,serif;"> General Description</span></h1>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">2.1</span><span style="font-family:times new roman,serif;"> System Context</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">EEG/ERP Portal is a standalone product developed as a web-based application. It is a new project and is not dependent on other applications or components. Functionality of the Portal is only dependent on remote PostgreSQL database for storing experimental data and metadata. </span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">2.2</span><span style="font-family:times new roman,serif;"> Functionality of Product</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">EEG/ERP Portal provides the following main features:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Registration and log-in</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Registration of research groups and managing them</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Storing, updating and sharing experiments</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Storing, updating and sharing experimental scenarios</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Publishing and editing articles and comments</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Full-text and advanced search</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Analyzing experimental data</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Adding and updating experimental environments and other parameters</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Administration</span></span></li>
</ul>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">2.3</span><span style="font-family:times new roman,serif;"> Class of Users</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><strong><span style="font-family: times new roman,serif;">Anonymous user</span></strong><span style="font-family: times new roman,serif;"> is able to register.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><strong><span style="font-family: times new roman,serif;">Registered user </span></strong><span style="font-family: times new roman,serif;">has read-only access to public experiments and scenarios. He/she is able to register another person or research group.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><strong><span style="font-family: times new roman,serif;">Registered user – member of group</span></strong><span style="font-family: times new roman,serif;"> has – in addition to <em>registered user</em> – read-only access to private experiments and scenarios of research groups, where he/she is a member.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><strong><span style="font-family: times new roman,serif;">Experimenter</span></strong><span style="font-family: times new roman,serif;"> has to be member of any group. He/she has read-only access to public and group experiments and scenario. He/she is able to add his/her own experiment or scenario and to edit them. He/she also can add subject persons.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><strong><span style="font-family: times new roman,serif;">Administrator </span></strong><span style="font-family: times new roman,serif;">has access to all experiments, scenarios and personal data. He/she is able to watch history of downloading and can also change permission of other users. </span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">2.4</span><span style="font-family:times new roman,serif;"> Design and Implementation Restrictions</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">EEG/ERP Portal is written in Java language. It uses Spring MVC framework. Access to the database ensures framework Hibernate with JPA annotations. For presentation layer, the framework Wicket is used.</span></span></p>
<h1 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.</span><span style="font-family:times new roman,serif;"> System functionality</span></h1>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.1</span><span style="font-family:times new roman,serif;"> Registration and Log-in</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user of the EEG/ERP Portal is able to register filling the registration form. When a user hits the <em>registration</em> button, the filled form is validated (non-empty fields, valid email address, unique account name, double checking of password, and captcha). When validated, the unconfirmed registration is stored into the database.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A confirmation email will be sent to the user’s email. When hitting the confirmation link, the registration is changed to confirmed.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">When confirmed, a user is able to log-in filling the log-in form in homepage. This form is compared by credentials stored in the database. If the credentials match, a user is logged-in. A user is also able to log-in via his/her Facebook or LinkedIn account.&nbsp; </span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">If a user forgets his/her password, system sends him/her newly generated password via email (after he/she fills his/her username).</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.2 </span><span style="font-family:times new roman,serif;">Managing account</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A logged user is able to manage his/her account clicking on <em>My account</em> link on the top of a page. It provides following features:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Account overview – A user can look at his/her account summary and group membership</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Change password – A user is requested for filling his/her old password and for filling the new password twice. This form is validated; the old password must match with the password stored in the database. When validated, the new password is stored into the database</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Social networks – A user can link his/her account with his/her LinkedIn or Facebook account.</span></span></li>
</ul>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.3</span><span style="font-family:times new roman,serif;"> Articles</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A registered user is able to create and publish articles. He/she is requested for filling the title of an article and a text of this article. Title and text are validated (non-empty fields, max length of title/text).</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Users are able to comment articles or can comment previous comments. An owner of an article or a comment is able to edit or delete (the comment) it.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Users are able to choose by the checkbox, whether they want to display articles posted via LinkedIn as well. </span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.4</span><span style="font-family:times new roman,serif;"> Search</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The feature Search is split into two types:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Full-text search is available for all registered users on the top of a page. A user fills a text field and hits the <em>Search</em> button. Full-text search goes over data/metadata stored into the database and LinkedIn articles. It displays related results to the result page.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Advanced search is divided into three groups:</span></span>
		<ul>
			<li style="text-align:justify;">
				<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Experiment search – It search data/metadata related to experiment. A user is able to select field and fill requested string. The search algorithm returns experiments that contain the string in a specific field (start time, end time, gender, scenario name, temperature, environment note, hardware).</span></span></li>
			<li style="text-align:justify;">
				<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Scenario search – It search data/metadata related to scenario. A user is able to select field and fill requested string. The search algorithm returns scenarios that contain the string in a specific field (title, length, description).</span></span></li>
			<li style="text-align:justify;">
				<span style="font-size:14px;"><span style="font-family: times new roman,serif;">People search – It search data/metadata related to person. A user is able to select field and fill requested string. The search algorithm returns persons that contain the string in a specific field (name, surname, gender, year of birth, note).</span></span></li>
		</ul>
	</li>
</ul>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user is able to add new fields and set conditions among field (and/or).</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.5</span><span style="font-family:times new roman,serif;"> Experiments</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The experiments section is available from main menu on the top of a page clicking on label <em>Experiments</em>. A registered user is able to display all public experiments. If a user is a subject person, he/she is also able to display experiments, where he/she is a subject (even if they are private). The button <em>All experiments</em> in the left menu displays these experiments as well.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The button <em>Me as subject</em> causes that DAO finds and the presentation layer displays all experiments, where the user is a subject person.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Registered user have also access to their own experiments (if they are or was experimenters) hitting the button <em>My experiments</em> in the left menu. System finds and displays all experiments that the user owns.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Experimenters are able to add their own experiments. When a user hits the button <em>Add experiment</em> in the left menu, the wizard form is displayed. This form is divided into three parts:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Scenario – An experimenter fills related research group, used scenario, start and end time, subject person, and experimenters. This form is validated (non-empty fields, valid time and date). Hitting the button <em>Next</em>, the environment part is displayed.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Environment – An experimenter fills used hardware and software, if the subject has any disease and uses any pharmaceuticals, the environment temperature and note. This form is validated (non-empty fields, length of the note, correct format of temperature). Hitting the button <em>Next</em>, the data part is displayed. Hitting the button <em>Previous</em>, the filled scenario part is displayed. </span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Data – An experimenter uploads data file(s). The field <em>file(s)</em> must not be empty. Hitting the button <em>Finish</em>, the experiment is stored into the database and the experimenter is set as an owner. Hitting the button <em>Previous</em>, the filled environment part is displayed.</span></span></li>
</ul>
<p dir="ltr" style="text-align:justify;">
	&nbsp;</p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">//TODO Licenses</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">List of experiments (all, me as subject, my experiments) provides an opportunity to display a detail of selected experiment. Detail includes data and metadata, and provides to users following features:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Download experiment – After hitting the button <em>Download experiment</em> on the bottom of the page, the downloading form is displayed. A user chooses what data and metadata wants to download (only owner and administrator can download personal data). Then the system creates a zip file containing selected data/metadata for download.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Edit experiments – Owners and administrators are able to edit stored experiments. The filled wizard is displayed when a user hits the button <em>Edit</em>.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Add additional parameters – Owners and administrators are able to add additional parameters. When a user click on the button <em>Add additional parameters</em>, the form allowing the addition is displayed.</span></span></li>
</ul>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">List of experiments also provides an opportunity to direct download the experiment without looking at the detail. The link <em>Download</em> displays the downloading form of the selected experiment. A user chooses what data and metadata he/she wants to download. The list provides services for analyzing data of selected experiment (see paragraph 3.6). displays the downloading form of the selected experiment. A user chooses what data and metadata he/she wants to download. The list provides services for analyzing data of selected experiment (see paragraph 3.6). displays the downloading form of the selected experiment. A user chooses what data and metadata he/she wants to download. The list provides services for analyzing data of selected experiment (see paragraph 3.6).</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.6 </span><span style="font-family:times new roman,serif;">Data Analyzing</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">When a user wants to analyze data from any experiment, he/she displays a list of experiments, select requested experiment and hits the link <em>Services</em>. </span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The EEG/ERP Portal sends a request to the EEG Data Processor and obtains list of available methods. A user chooses the method and click on the button <em>Next</em>. System obtains a list of requested parameters and displays a form. When a user fills the form and click on the button <em>Run</em>, data and parameters are send to EEG Data Processor. Obtained result is stored into the database and the user is set as an owner.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user is able to obtain results by hitting the button <em>Services results</em> in the left menu. A list of results is displayed and he/she is able to download or delete them. </span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.7</span><span style="font-family:times new roman,serif;"> Scenarios</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The scenarios section is available from main menu on the top of a page clicking on label <em>Scenarios</em>. A registered user is able to display all public scenarios. If a user owns any scenarios, these scenarios are displayed as well. All these scenarios are also available by clicking on <em>All scenarios</em> in the left menu.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user is able to display his/her own scenarios by hitting the button <em>My scenarios</em> in the left menu.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">An experimenter is able to add his/her own scenario by clicking on the button <em>Add scenario</em>. System displays the form and a user fills scenario details. This form is validated (unique and length of the title, length of the description, format of the length field). Uploading scenario file is optional. Hitting the button <em>Save</em>, the scenario is stored into the database and the user is set as an owner.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">List of scenarios (all/my) provides an opportunity to display a detail of selected scenario. An owner is able to edit id. If the scenario contains a file, a user is able to download it.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">List of scenarios also provides an opportunity to direct download the scenario (the button <em>Download</em>) if the selected scenario contains it.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.8</span><span style="font-family:times new roman,serif;"> Groups</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The groups section is available from main menu on the top of a page clicking on label <em>Groups</em>. When a user hits this label or the button <em>All groups</em> in the left menu of this section, system displays all registered groups. The list of all groups provides an opportunity to display a detail of selected group. This detail includes name and description of this group. A user is able to request a membership when he/she clicks on button <em>Membership request</em> in the detail of the group. This request is sent by email to an administrator of the group.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The button <em>My groups</em> displays groups, where a user is a member. This list also provides an opportunity to display a detail of selected group. This detail includes name and description of this group and provides an opportunity to display a list of members by the button <em>List of members</em>.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A member of any group is able to request the change of his/her group role. The button <em>Roles</em> in the left menu displays a form, where a user chooses the group and requested role. When he/she clicks on the button <em>Send request</em>, the system sends this request to an administrator of this group by email.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user is able to create his/her research group. The button <em>Create group</em> in the left menu displays a form and the user fills name and description of the group. This form is validated (non-empty fields, unique name, length of name and description). When a user clicks on the button <em>Save</em>, the group is stored into the database and the user is set as an administrator of the group. He/she is able to add members.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.9</span><span style="font-family:times new roman,serif;"> People</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The people section is available from main menu on the top of a page clicking on label <em>People</em>. When a user hits this label or the button <em>All people</em> in the left menu of this section, system displays all registered or added persons.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">This list provides an opportunity to display a detail of selected person. Experimenters and administrators of the EEG/ERP Portal are able to see all personal data.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Administrators are able to edit personal data clicking on the button <em>Edit</em>.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Experimenters and administrators are able to add a new person. When a user clicks on the button <em>Add person</em>, the system displays a form. This form is similar to the registration form and is also validated (see the paragraph 3.1). Password to this person is automatically generated and sent to a person’s email. Confirmation is not required.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.10</span><span style="font-family:times new roman,serif;"> Lists</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The lists section is available from main menu on the top of a page clicking on label <em>Lists</em>. The left menu of this section includes following lists:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Hardware</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Software</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Disease</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Pharmaceuticals</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Project type</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Optional parameters</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">File metadata</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Weather</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Artifacts</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Artifact removal</span></span></li>
</ul>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">When a user clicks on any button (e.g. <em>Hardware</em>), the list of selected items (e.g. hardware) is displayed. Items are divided into default (available for all groups) and group items. The page with list of items includes group filter. A user can select a group and the system displays items belonging to the selected group.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">A user is able to add/edit an item. He/she is requested to fill a form and hit the button <em>Save</em>. All forms are validated (non-empty fields, if they are required, and length of fields). A user chooses the group that the item belongs to.</span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">These items are used in wizard for adding experiments.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.11</span><span style="font-family:times new roman,serif;"> History</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Downloading of experiments, data, and scenario files is stored into history (the database). Section history is available for administrators only. When an administrator clicks on the label <em>History</em> in main menu on the top of a page, the graphic visualization of history is displayed. An administrator can switch among daily, weekly and monthly history using buttons in the left menu of this section.</span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">3.12</span><span style="font-family:times new roman,serif;"> Administration</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">The administration section is available only for administrators. It allows to administrators changing role of other users.</span></span></p>
<h1 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">4.</span><span style="font-family:times new roman,serif;"> Requirement for External Interface</span></h1>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">4.1</span><span style="font-family:times new roman,serif;"> User Interface</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:14px;"><span style="font-family: times new roman,serif;">User interface of the EEG/ERP Portal is accessible via web browser. Any web page is divided into following sections:</span></span></p>
<ul dir="ltr">
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Main menu – is set on the top of any page. It includes the logo, login (logout), account management, full-text search, and section links.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Left menu – is set on the left of any page (excluding homepage and registration page). Content of the left menu is dependent on selected section.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Content – is set on the center-right of any page and includes content of a page.</span></span></li>
	<li style="text-align:justify;">
		<span style="font-size:14px;"><span style="font-family: times new roman,serif;">Footnote – is set on the bottom of any page. </span></span></li>
</ul>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">4.2</span><span style="font-family:times new roman,serif;"> Software </span><span style="font-family:times new roman,serif;">Interface</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-style:normal;"><span style="font-family:times new roman,serif;"><span style="font-size:12.0pt;">EEG/ERP Portal is running on Linux operating system. It uses Java 1.6 and Jetty web server 6.1.9. Data are stored in PostgreSQL database.</span></span></span></p>
<h2 dir="ltr" style="margin-left:0cm;text-align:justify;">
	<span style="font-family:times new roman,serif;">4.3</span><span style="font-family:times new roman,serif;"> Communication </span><span style="font-family:times new roman,serif;">Interface</span></h2>
<p dir="ltr" style="text-align:justify;">
	<span style="font-style:normal;"><span style="font-family:times new roman,serif;"><span style="font-size:12.0pt;">EEG/ERP Portal is a web application therefore, a web browser is required. This application is controlled by a mouse and a keyboard.</span></span></span></p>
<p dir="ltr" style="text-align:justify;">
	<span style="font-size:18px;"><strong><span style="font-family: times new roman,serif;">Attachment A: List of Abbreviations</span></strong></span></p>
<p dir="ltr" style="text-align:justify;">
	EEG – electroencephalography</p>
<p dir="ltr" style="text-align:justify;">
	ERP – event-related potential</p>
<p dir="ltr" style="text-align:justify;">
	MVC – model – view – controller</p>
<p dir="ltr" style="text-align:justify;">
	JPA – Java persistence API</p>
<p dir="ltr" style="text-align:justify;">
	DAO – data access object</p>
<p dir="ltr" style="text-align:justify;">
	SQL – structured query language</p>

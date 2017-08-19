# Introduction
[DataTables](https://datatables.net) is a powerful jQuery plugin to show tabular information. Data can be paginated, sorted, searched and the api allows you to do anything you wish. And it's responsive too!

The Yada Framework has some built-in functions to make the use of DataTables even easier.

# Quick Tutorial
Suppose you want to show a table of registered users. The table should allow you to paginate, sort, search, add/delete and edit users.

![DataTable user example](http://studio.ghezzi.net/github-assets/datatable-user-small.jpg)

You need the following:

1. an @Entity for users
1. some HTML code to place the table
1. javascript code to initialise and load the table
1. a @Controller to return table data as json
1. classic add/edit/delete code for the elements

## @Entity
The @Entity should be annotated with Jackson's @JsonView in order to return only the needed data:

	@Entity
	public class UserProfile {
		public static class SimpleJson{}
		
		@JsonView(UserProfile.SimpleJson.class)
		private String nome;

		@Column(length=32)
		private String privateStuff;
	...

## HTML
The quickest way to place a DataTable on page is to use a yada snippet:

	<div th:replace="/yada/dataTableCrud(tableId='userTable',columns=${ {'ID','Abilitato','Alias','Email','Nome','Cognome','Tipo','Registrazione','Login'} })"></div>

You could also write the standard DataTable markup of course.

## Javascript
The yada.dataTableCrud() function initialises the table:

	<script type="text/javascript" th:inline="javascript">
	//<![CDATA[
	$(function() {
		yada.dataTableCrud($('#userTable'), 
			[[@{/gestione/ajaxUserProfileTablePage}]], 
			['id', 
			 {data:'enabled',name:'userCredentials.enabled'}, 
			 'publicName', 
			 {data:'email',name:'userCredentials.username'}, 
			 'nome', 
			 'cognome', 
			 {data:'tipo',searchable:false,orderable:false}, 
			 {data:'registrazione',name:'userCredentials.creationDate'}, 
			 {data:'loginDate',name:'userCredentials.lastSuccessfulLogin'} 
			 ],
			{
				"url":[[@{/gestione/ajaxEditUserProfileForm}]],	// Url for add/edit button
				"title": [[#{button.edit}]]   // Tooltip
			},
			{
				"url":[[@{/gestione/ajaxDeleteUserProfile}]], // Url for delete button
				"title": [[#{button.delete}]]	// Tooltip
			},
			[ [ 2, 'desc' ] ], 
			10);
	});
	//]]>
	</script>

All fields are explained in yada.datatables.js

## @Controller
A few lines in the controller implement data fetch and pagination:

	@Autowired private YadaDataTableDao yadaDataTableDao;

	@RequestMapping(value="/ajaxUserProfileTablePage")
	@JsonView(UserProfile.SimpleJson.class)
	@ResponseBody public Map<String, Object> ajaxUserProfileTablePage(YadaDatatablesRequest yadaDatatablesRequest, Locale locale) {
		return yadaDataTableDao.getJsonPage(yadaDatatablesRequest, UserProfile.class, locale);
	}

## add/edit/delete
These operations can be implemented as normal ajax actions.
By default there are three big buttons on the bottom for add/edit/delete operations. The respective urls are defined when calling yada.dataTableCrud(). In the example above the delete url is /gestione/ajaxDeleteUserProfile and the add/edit url is /gestione/ajaxEditUserProfileForm.
The same urls are called when clicking on the edit/delete icons at the end of a row.

Delete operations always have a confirmation box. The controller receives a `Long[] id` of ids to be deleted.
For Edit operations, the controller receives a single id.

The most convenient way of dealing with add/edit is by means of a @ModelAttribute in the controller:

	@ModelAttribute("userProfile")
	public UserProfile addUserProfile(@RequestParam(value="id", required=false) Long id) {
		UserProfile toEdit = null;
		Exception exception = null;
		if (id!=null) {
			try {
				toEdit = userProfileRepository.findOne(id);
			} catch (Exception e) {
				exception = e;
			}
			if (toEdit==null) {
				log.error("Can't find UserProfile with id={} - (creating new)", id, exception);
			} else {
				log.debug("UserProfile {}-{} fetched from DB as ModelAttribute", id, toEdit.getPublicName());
			}
		}
		if (toEdit==null) {
			toEdit = new UserProfile();
			YadaUserCredentials yadaUserCredentials = new YadaUserCredentials();
			yadaUserCredentials.changePassword(yadaUtil.generateClearPassword(), passwordEncoder);
			yadaUserCredentials.setChangePassword(true);
			yadaUserCredentials.setEnabled(true);
			toEdit.setUserCredentials(yadaUserCredentials);
		}
		return toEdit;
	}

The userProfile is then injected in the add/edit methods or used to open an initial modal with a form:

	@RequestMapping("/ajaxEditUserProfileForm")
	public String ajaxEditUserProfileForm() {
		return "/gestione/fragments/userProfileEditForm";
	}

	@RequestMapping(value="/ajaxAddOrUpdateUserProfile", params={"yadaconfirmed"})
	public String ajaxAddOrUpdateUserProfileConfirmed(@ModelAttribute("userProfile") UserProfile userProfile, BindingResult userProfileBinding, Model model) {
		ValidationUtils.rejectIfEmptyOrWhitespace(userProfileBinding, "userCredentials.username", "validation.value.empty");
    ...



TO BE CONTINUED...
 

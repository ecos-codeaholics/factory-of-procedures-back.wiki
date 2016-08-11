Routes
restful route (plurals)	Noun	HTTP Action	Operation Bussines
/users/citizens/{profile info}	Citizen	POST	createCitizenProfile
/users/citizens/{id}	Citizen	GET	getCitizenProfile
/users/citizens/	Citizen	GET	getAllCitizenUsers
/users/sessions/{auth info}	Session	POST	loginCitizenProfile
/users/sessions/	Session	DELETE	logoutCitizenProfile
/users/superadmins/{profile info}	Super	POST	createSuperAdminProfile
/users/superadmins/{id}	Super	GET	getSuperAdminProfile
/users/superadmins/{id}/mayoralties/	Mayoralty	GET	getListofAllMayorlties
/users/superadmins/{id}/mayoralties/{mayorralti info}	Mayoralty	POST	createMayoralty
/users/superadmins/{id}/procedures/	Procedure	GET	getListofAllProcedures
/users/superadmins/{id}/procedures/{procedure info}	Procedure	POST	createProcedure
/users/superadmins/{id}/users/functionaries/{rol info}	Funcationaries	UPDATE	update
/users/superadmins/{id}/users/admins/	Admins	GET	getListOfUserAdmins

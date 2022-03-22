Kode.bar has been developed in order to facilitate web site development. 

It has several layers: 
* the **core** layer, common to all
* the **app** layer, common to all sites using the app (set in the site settings)
* the **theme** layer, common to all sites which include the theme (set in the site settings)
* the **site** layer.

Every layer can be further separated into the site role or type.
* site and types are set in the site settings.
* site types are public/member/admin.
* site roles can be anything (frontpage,booking, etc)
* each type or role have their own directory, which path corresponds to the requested uri (although path aliases are still possible)

The uri path refers to the path in the site typ


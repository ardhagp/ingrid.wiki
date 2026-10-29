# Ingrid Application Infrastructure
```mermaid
flowchart TD
id1(🧑‍💻 Dev / Collaborator) -- Make changes --> id2(🐙 Github Repository)
id3(Nuget) -- Import --> id2(🐙 Github Repository)
id2(🐙 Github Repository) -. Notification .-> id19(🟪 Discord)
id2(🐙 Github Repository) -- CI/CD --> id4(♾️ Azure Devops)
id4(♾️ Azure Devops) -. Notification .-> id19(🟪 Discord)
id2(🐙 Github Repository) -- Backup --> id5(Cloudback)
id2(🐙 Github Repository) -. Analyze .-> id6(🔴 Sonar)
id4(♾️ Azure Devops) -- Build / Compile --> id7(💽 Ingrid .NET)
id7(💽 Ingrid .NET) -- Packaging --> id8(📦 Clickonce Package)
id7(💽 Ingrid .NET) -- Compress --> id9(🗜️ .zip Files)
id8(📦 Clickonce Package) -- Transfer --> A@{ shape: cloud, label: "🔥 Backblaze"}
id9(🗜️ .zip Files) -- Transfer --> A@{ shape: cloud, label: "🔥 Backblaze"}
A@{ shape: cloud, label: "🔥 Backblaze"} -. Update URL .-> id11(🌏 Github Pages)
id11(🌏 Github Pages) -- User Download & Install --> id12(💽 Ingrid .NET)
id11(🌏 Github Pages) -. Send Ping .-> id17(🟢 UptimeRobot)
id11(🌏 Github Pages) -. Update Dashboard .-> id18(📈 Google Analytics)
id11(🌏 Github Pages) -. Heartbeats .-> id16(Betterstack)
id17(🟢 UptimeRobot) -. Notification .-> id19(🟪 Discord)
id12[[💽 Ingrid .NET]] -. Store Data .-> id14(🦀 Aiven.io)
id12[[💽 Ingrid .NET]] -. Logging & Heartbeats .-> id16(Betterstack)
id14(🦀 Aiven.io) -. Fetch Data .-> id12[[💽 Ingrid .NET]]
id14(🦀 Aiven.io) -. Send Ping .-> id17(🟢 UptimeRobot)
id12[[💽 Ingrid .NET]] -. Store Data .-> id15[(🗄️ Local Databases)]
id15[(🗄️ Local Databases)] -. Fetch Data .-> id12[[💽 Ingrid .NET]]
id12[[💽 Ingrid .NET]] -- Store File --> A@{ shape: cloud, label: "🔥 Backblaze"}
A@{ shape: cloud, label: "🔥 Backblaze"} -- Fetch File --> id12[[💽 Ingrid .NET]]
id12[[💽 Ingrid .NET]] -- Open Ingrid .NET in Windows Desktop --> id13(👱 User)
id1(🧑‍💻 Dev / Collaborator) -- Make changes --> id200(Appsmith)
id200(Appsmith) -- Backup --> id2(🐙 Github Repository)
id200(Appsmith) -. Publish .-> id201(🌏 Appsmith Public URL)
id201(🌏 Appsmith Public URL) -. User Access URL .-> id202[[📱 Ingrid FS]]
id202[[📱 Ingrid FS]] -. Heartbeats .-> id16(Betterstack)
id202[[📱 Ingrid FS]] -. Store Data .-> id14(🦀 Aiven.io)
id14(🦀 Aiven.io) -. Fetch Data .-> id202(📱 Ingrid FS)
id202(📱 Ingrid FS) -- Store File --> A@{ shape: cloud, label: "🔥 Backblaze"}
A@{ shape: cloud, label: "🔥 Backblaze"} -- Fetch File --> id202[[📱 Ingrid FS]]
id202[[📱 Ingrid FS]] -. Open Ingrid FS In Mobile Browser .-> id13(👱 User)
id19(🟪 Discord) -. Notification .-> id13(👱 User)
```

# Ingrid Roadmap
```mermaid
gitGraph TB:
branch "Ingrid .NET"
commit id: "System Design"
commit id: "Ingrid Cloud Services Setup and Integration"
commit id: "Ingrid .NET Development" tag: "Current Phase"
branch "Ingrid FS"
checkout "Ingrid .NET"
commit id: "Ingrid .NET Documentation"
checkout "Ingrid FS"
commit id: "Ingrid FS Development"
commit id: "Ingrid FS Documentation"
checkout "Ingrid .NET"
commit id: "Build Packaging"
checkout "Ingrid FS"
commit id: "Publish"
checkout "Ingrid .NET"
commit id: "Distribution to Cloud Storage and Web Page"
merge "Ingrid FS" id: "Setup User Database and Cloud Storage"
commit id: "Trial and Demo"
commit id: "Ready For Operational"
```

# Ingrid Database Table Structure
```mermaid
erDiagram
    sys_client ||--|{ man_company : has
    sys_client{
        client_id bigint_un_ai PK
        client_name varchar(45)
        client_code varchar(255)
    }
    man_company ||--|{ man_department : has
    man_company{
        company_id bigint_un_ai PK
        company_code varchar(10) 
        company_name varchar(255) 
        company_searchterm1 varchar(255) 
        company_searchterm2 varchar(255) 
        company_description varchar(255)
        company_client bigint_un_ai
        company_token char(32)
        company_datecreated datetime
        company_datelastmodified datetime
    }
    sys_client ||--|{ man_department : has
    man_department{
        department_id bigint_un_ai PK
        department_company bigint FK
        department_code varchar(10) 
        department_name varchar(50) 
        department_description varchar(255)
        department_client bigint_un_ai
        department_token char(32)
        department_datecreated datetime
        department_datelastmodified datetime
    }
    man_department ||--|{ man_position : has
    sys_client ||--|{ man_position : has
    man_position{
        position_id bigint_un_ai PK
        position_department bigint FK
        position_code varchar(10)
        position_name varchar(50)
        position_description varchar(255)
        position_client bigint_un_ai
        position_token char(32)
        position_datecreated datetime
        position_datelastmodified datetime
    }
    man_position ||--|{ man_employee : assign
    sys_client ||--|{ man_employee : has
    man_employee {
        employee_id bigint_un_ai PK
        employee_personalidnumber varchar(16) 
        employee_fullname varchar(100) 
        employee_firstname varchar(50) 
        employee_lastname varchar(50) 
        employee_birthdate date 
        employee_birthplace varchar(100) 
        employee_gender varchar(6) 
        employee_address text 
        employee_number varchar(20) 
        employee_nickname varchar(5) 
        employee_position bigint FK
        employee_employmenttype bigint FK 
        employee_contracttype bigint FK
        employee_active tinyint
        employee_client bigint_un_ai
        employee_token char(32)
        employee_datecreated datetime
        employee_datelastmodified datetime
    }
    man_contracttype ||--|{ man_employee : sign
    sys_client ||--|{ man_contracttype : has
    man_contracttype{
        contracttype_id bigint_un_ai PK
        contracttype_code varchar(5) 
        contracttype_name varchar(50) 
        contracttype_description varchar(255)
        contracttype_client bigint_un_ai
        contracttype_token char(32)
        contracttype_datecreated datetime
        contracttype_datelastmodified datetime
    }
    employee_employmenttype||--|{ man_employee : is
    sys_client ||--|{ employee_employmenttype : has
    employee_employmenttype{
        employmenttype_id bigint_un_ai PK
        employmenttype_code varchar(10)
        employmenttype_name varchar(50)
        employmenttype_description varchar(255)
        employmenttype_client bigint_un_ai
        employmenttype_token char(32)
        employmenttype_datecreated datetime
        employmenttype_datelastmodified datetime
    }
    sys_user||--|| man_employee : has
    sys_client ||--|{ sys_user : has
    sys_user{
        user_id char(32) PK
        user_employee char(32) FK
        user_username varchar(10)
        user_password varchar(255)
        user_datecreated datetime
        user_lastlogin datetime
        user_locked tinyint
        user_root tinyint
    }
    sys_user||--|{ sys_useraccess : role
    sys_useraccess{
        useraccess_id char(32) PK
        useraccess_user char(32) FK
        useraccess_module char(32) FK
        useraccess_view tinyint
        useraccess_add tinyint
        useraccess_edit tinyint
        useraccess_delete tinyint 
    }
    sys_module||--|{ sys_useraccess : has_access
    sys_client ||--|{ sys_module : has
    sys_module{
        module_id char(32) PK
        module_modulegroup char(32) FK
        module_code varchar(10)
        module_name varchar(100)
        module_description varchar(255)
        module_appminimumver varchar(10)
        module_ismaintenance tinyint
        module_issystem tinyint
        module_lockafter int
    }
    sys_modulegroup||--|{ sys_module : has
    sys_client ||--|{ sys_modulegroup : has
    sys_modulegroup{
        modulegroup_id char(32) PK
        modulegroup_name varchar(50)
        modulegroup_description varchar(255)
    }
```
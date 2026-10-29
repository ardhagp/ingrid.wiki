# INGRID INFRASTRUCTURE & FLOWCHART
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

# INGRID ROADMAP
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
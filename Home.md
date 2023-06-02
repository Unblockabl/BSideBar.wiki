Welcome to the BSideBar wiki!

To use BSideBar, download the source code from the releases page and put BSideBar.jar inside the plugins folder of your server.
Then, add BSideBar as a dependency, (here is how to do it on InteliJ Idea):

Go to File -> Project structure

![image](https://github.com/Unblockabl/BSideBar/assets/82702406/c8a34d76-667a-446e-8986-61f1aeeaa158)

Then select libraries

![image](https://github.com/Unblockabl/BSideBar/assets/82702406/450f782b-9d67-4a05-ac36-6824b9483fac)

Press + and select Java

![image](https://github.com/Unblockabl/BSideBar/assets/82702406/0fde91b5-6894-4d1a-ab5b-2e64a9d9e52d)

In the file selector, select BSideBar.jar then click apply and OK.

In a class of your choice (usually main) you will need this code:
`    BSideBar sideBarApi = null;

    @Override
    public void onEnable() {
        sideBarApi = (BSideBar) Bukkit.getPluginManager().getPlugin("BSideBar");
    }`

You will need to register for the OnJoin event and put one of the below inside.

[`sideBarApi.createStaticSideBar(e.getPlayer(), "&4Side &7Bar Title", new String[] {"line1", "line2", "PlayerName: %player_name%"});`,](https://github.com/Unblockabl/BSideBar/wiki/Methods)

That will create a sidebar that ONLY updates when the player joins. The other one:

[`sideBarApi.createDynamicSideBar(e.getPlayer(), "Dynamic &4Title", new String[] {"line1", "line2", "%player_x%", "%player_y%"}, 5);`,](https://github.com/Unblockabl/BSideBar/wiki/Methods)

That will create a sidebar that updates every five ticks.
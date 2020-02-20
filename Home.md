**WordPress plugin - Multi Sync: Sync posts from your site to many other sites via Rest API**

**https://patcell.com/**

![](https://github.com/Patcell/multi-sync/blob/master/menu.png)

_This plugin use to sync content from your site (main site) to target site_

**You can:**

_- Sell or distribute your content to other sites **automatically**_

_- Migrate your web to new version with a few clicks_

_- Sync content from Staging, Test Environment to Production environment_

_- Update your satellite sites (sub-sites) from main site **automatically**_

_- And more_

**_We use WordPress API to sync, no need to enable multisite network_**

**Sync modes**
- Automatic: Auto sync posts from main site to target site whenever a new post is created
- Manual: choose date range (from date, to date) to sync to target site

----------------------

**Document guide for using Multi Sync**
----------------------

_**1. Install plugin "Application Passwords" at target site**_

Target site is needed to install this plugin to allow connecting via Rest API. 

- Access to target site and install "Application Passwords" plugin

![](https://github.com/Patcell/multi-sync/blob/master/App.png)

- At the target:
Go to WordPress Admin Area: Menu > Users > All Users

--> Choose Edit from 1 admin user, scroll at bottom of the page, you will se an area named "Application Passwords"

--> Input "New Application Password Name": ex: sync

--> Click "Add New", save the generated password. It's similar to "r0NW vqP1 H1Ci tB7P 4Z0r vD5U". Be sure to save this in a safe location. You will not be able to retrieve it.

_**2. Add new rule**_

![](https://github.com/Patcell/multi-sync/blob/master/Add%20new%20rule.png)

- Choose a name for this rule
- Input URL 
- Input admin username (target site)
- Input generated password at step 1

_**3. Publish rule**_
- At add new rule screen, click Publish
- The plugin will load categories from Target Site (category target site)

![](https://github.com/Patcell/multi-sync/blob/master/category%20target%20site.png)

- Choose categories you want to sync to specific category on target site
- Choose status after sync
- Enable "Keep published time" if you want to keep published time of the posts of your site

_**4. Enable rule**_

![](https://github.com/Patcell/multi-sync/blob/master/List%20rule.png)

- Click to the rule in the list or click "edit"
- Turn on "enable" option

![](https://github.com/Patcell/multi-sync/blob/master/enable.png) 

_**Remember**_ _click "Update" button when you change any options_

----------------------

_**Everything is ok now for automatically sync**_
----------------------
Whenever a post is created at main site, the new post will be synced to target site

----------------------

_**5. Manual Sync**_

![](https://github.com/Patcell/multi-sync/blob/master/manual.png)

- Enable manual option
- Choose "From Date" and "To Date"
- Choose "Time each Manual Sync (Second)": interval for every post sync
- Click "Sync Target Site"

_**6. Others**_
- Logs
- Export / Import rule
- Options



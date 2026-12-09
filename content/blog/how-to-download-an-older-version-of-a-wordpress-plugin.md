---
title: How to Download an Older Version of a WordPress Plugin
slug: how-to-download-older-version-w
date: 2026-12-08T17:56:00+05:30
image: ''
author:
  - Ronak Vanpariya
categories:
  - Technology
  - Solutions
tags:
  - WordPress Tips
description: Need to roll back a broken WordPress plugin update? Follow this step-by-step guide to download and install previous plugin versions directly from WordPress.org or via WP-CLI.
keywords:
  - download older plugin version
  - Plugin Version Rollback
draft: false
---

Sometimes a recent plugin update introduces a compatibility conflict with your theme, breaks a layout, or triggers an error after a WordPress core update. When you need to roll back to a previous release—or test a specific historical version in a staging environment—the official WordPress.org Plugin Directory keeps an archive of past versions available for direct download.

## Step-by-Step Guide to Downloading Previous Plugin Versions

### 1. Open the Plugin Page on WordPress.org

Go to the [WordPress.org Plugin Directory](https://wordpress.org/plugins/) and search for the plugin you want to roll back (for example, _WP Post Views_). Open its main listing page.

### 2. Click on "Advanced View" in the Right Sidebar

On the plugin's main page, look at the metadata sidebar on the right-hand side—right below the **Tags** section and above **Ratings**. Click the **Advanced View** link.

<figure><img src="/images/blog/advanced-view-link.jpg" alt="Advance View Link" title="Advance View Link"><figcaption>"Advanced View" link highlighted in the right sidebar</figcaption></figure>

### 3. Scroll Down to the "Previous Versions" Section

The Advanced View page displays technical stats, active version growth, and developer tools. Scroll past the charts until you reach the **Advanced Options** heading.

Directly under **Previous Versions**, you will see a dropdown menu (set to **Development Version** by default) next to a blue **Download** button.

<figure><img src="/images/blog/download-older-version-selector.jpg" alt="&quot;Download&quot; button under Advanced Options" title="&quot;Download&quot; button under Advanced Options"><figcaption>"Download" button under Advanced Options</figcaption></figure>

### 4. Select Your Version and Download the ZIP File

1. Click the dropdown menu to view all archived release numbers for the plugin.
2. Select the exact version number you need.
3. Click **Download** to save the plugin's `.zip` archive to your computer.

## How to Install the Downloaded Older Version

Once you have the `.zip` file on your computer:

1. Log in to your WordPress admin dashboard and go to **Plugins → Add New Plugin**.
2. Click **Upload Plugin** at the top of the page.
3. Choose the `.zip` file you just downloaded and click **Install Now**.
4. When WordPress detects that a newer version is already installed, click **Replace current with uploaded** to complete the downgrade.

## Important Security & Best Practice Notes

- **Test on staging first:** Rolling back a plugin can occasionally cause database schema mismatches if a newer version altered database tables. Always test downgrades on a staging site and take a full backup first.
- **Security patches:** As WordPress.org notes in the Advanced Options notice, older plugin versions may contain unpatched security vulnerabilities. Only use an older version temporarily while waiting for the developer to fix a bug, and update again once a stable patch is released.

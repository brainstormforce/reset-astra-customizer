# Astra Customizer Reset #
**Contributors:** [brainstormforce](https://profiles.wordpress.org/brainstormforce)  
**Tags:** astra theme, customizer reset, reset astra customizer, reset astra theme  
**Tested up to:** 7.2  
**Stable tag:** 1.1.1  
**Requires at least:** 5.3  
**Requires PHP:** 5.6  
**License:** GPLv2 or later  
**License URI:** https://www.gnu.org/licenses/gpl-2.0.html  

This plugin helps to reset customizer settings for the Astra theme, with a preview before you publish.

## Description ##

Astra Customizer Reset plugin resets all Astra customizer settings to their defaults. The plugin will serve to <a href="https://wordpress.org/themes/astra/" target="_blank"> Astra </a>WordPress theme only.

It adds a "Reset All" button in the customizer. It opens a menu where you can reset in the preview first and publish when you are happy, or reset and publish right away. It can also export your settings before you reset, with the free Import / Export Customizer Settings plugin. The menu installs and activates that plugin for you if needed.

### When it can be used? ###

This is helpful when you experiment with various customizer options to explore the power of the theme and then want to start over. OR wish to set a new design line for the website.

The reset button will take you back at the initial state with the theme.

This will affect only customizer settings like layouts, typography, colors, buttons, etc.

## Installation ##

1. Install the Astra Customizer Reset plugin either via the WordPress plugin directory, or by uploading the files to your server at wp-content/plugins.
2. After activating, you can reset the WordPress customizer options from customizer interface.

## Frequently Asked Questions ##

### Where to find a customizer reset button? ###

Once you install and activate this plugin, go to Appearance > Customize. The Reset All button will appear at the top of the customizer, next to Publish. Click it to choose how to reset.

### Can I reverse customizer reset action? ###

Use "Reset in Preview" if you are not sure. It shows the default settings in the preview only. Close or reload the customizer without clicking Publish and your settings stay as they were.

Once a reset is published, or if you use "Reset and Publish Now", it can not be reverted. You will have to set all the choices again by hand. To be safe, export your settings first. In the Reset All menu, "Export Settings First" downloads your published settings as a file, using the Import / Export Customizer Settings plugin. If that plugin is not active yet, the menu shows "Back Up Settings First", which installs and activates it for you, then downloads the file. To restore the settings, import the file in Astra > Settings.

### What is the difference between "Reset in Preview" and "Reset and Publish Now"? ###

Both give the same clean start as a new site. The difference is when the reset is saved.

"Reset in Preview" shows the reset in the preview first. Nothing changes on your live site until you click Publish, and you can still change settings before you publish. It saves the default values of the settings you can change in the customizer, so they will not follow changes to the defaults in later Astra versions.

"Reset and Publish Now" removes all saved Astra settings at once and reloads the customizer. Your live site changes right away.

## Screenshots ##

1. The Reset All button next to Publish in the Astra customizer
2. The Reset All menu: Reset in Preview, Export Settings First, and Reset and Publish Now

## Changelog ##

### 1.1.1 ###
- Improvement: Compatibility with WordPress 7.2.
- Fix: Clicking Publish after "Reset in Preview" failed with an error on sites with many settings, such as sites using Astra Pro.

### 1.1.0 ###
- New: Reset All now opens a menu with two options: "Reset in Preview" and "Reset and Publish Now".
- New: Reset in Preview shows the default settings first. Your live site does not change until you click Publish.
- New: Export a backup from the Reset All menu before you reset. It installs and activates the Import / Export Customizer Settings plugin if needed.
- Improvement: The Reset All menu works with the keyboard and screen readers.

### 1.0.7 ###
- Fix: Reset All button layout broken in WordPress 7.0+ Customizer.
- Fix: RTL layout support for the Reset All button.
- Fix: Site logo (custom_logo) not being reset when using the customizer reset button.

### 1.0.6 ###
- Improvement: Compatibility with Astra 4.0.0.

### 1.0.5 ###
- Improvement: Compatibility for Astra Global Palette and Typography Preset options.

### 1.0.4 ###
- Fix: White label settings does not get applied for the theme name.

### 1.0.3 ###
- Improvement: Updated strings in the warning box.

### 1.0.2 ###
- Improvement: Hardened the security of plugin
- Improvement: Compatibility with latest WordPress PHP_CodeSniffer rules

### 1.0.1 ###
* Fix: The stored version number of the theme is not resetted now. This will still be retained after reset.

### 1.0.0 ###
* Initial release.

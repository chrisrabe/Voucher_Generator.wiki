# Voucher Generation Version 1.0.0

This is a guide for version 1.0.0 of the voucher generator. It contains descriptions of what each button will do in each view and what is required for them. This guide is completely optional to read because majority of the user interface is designed to be intuitive for anyone to figure out, but if you want a detailed documentation of the whole thing, here it is.

### Home View
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/home_view.png?raw=true)

Contains four buttons, each button leads to another view. I intentionally made this the first thing which the user would see in order to introduce the navigation system used in all the views. I say "if you see this grid, it means you can go to another view".

Hovering your mouse above a button of the home view will display a tool tip containing where the button would lead. The tool tip will not be available in the smaller navigation grids. The navigation grid will always be on the top-left corner of each view in this version.

### IO View
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/io_view.png?raw=true)

This is where you save and load your generated vouchers. Once again, the icons are very generic so it should be intuitive to figure out which one is save and which one is load. If you are still struggling, there are HEAPS of hints I've placed for you to figure it out, e.g when you click on the buttons, it explicitly says "choose save / load operation", and if you hover your mouse above the button, it gives you a tool tip describing what the button will do.

If you want some [export samples](https://github.com/chrisrabe/Voucher_Generator/wiki/Export-Samples), there is a section in the wiki page which shows how each vouchers are exported.

### Description View
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/desc_view.png?raw=true)

This view is where you add, remove and edit descriptions. The image above shows what each button will do. The distribute button distributes (that's why it's called a distribute button) the descriptions to all the generated vouchers. If no vouchers are detected, then the software complains. Please note that it OVERWRITES all the descriptions of all the vouchers. If you do not want the vouchers to be overwritten, it's safer to save those vouchers, generate a new set and then load the old set.

### Settings View

This view contains information about what characters are used when generating the ids for the vouchers, as well as the overall look and feel of the software. Of course, **the configurations are not currently saved in this version**, but in later versions, I aim to save all the configurations.

#### Encode Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/config_view1.PNG?raw=true)

This toggles which character groups should be used or not.

#### Character Group Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/config_view2.PNG?raw=true)

This allows you to add new character groups as well as modify existing ones.

#### Themes Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/config_view3.PNG?raw=true)

This allows you to change what the lists would look like. In this version, I currently have two themes available.

### Voucher View
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/voucher_view1.PNG?raw=true)

This view allows you to add or generate new vouchers. When adding a voucher manually, the description is compulsory. It is much easier to generate all the voucher codes and then specify the description in the description view and then distribute it. Why is it there? A long time ago, in a galaxy far far away, there was a young first-year who didn't know how to code properly; that first year was me. That is how I used to add vouchers in this generator. In reality, it's a pain in the ass to use. I just kept it there because it has sentimental value. You can use it if you want to experience how you would use this tool before it was even released (you don't have to use command line though, so that's one improvement).

When removing or editing a voucher, you have to select which one you want to edit or remove. In the previous version, you have to remember the id of the voucher in order to remove or edit it. If you can't remember it or selected the wrong one, tough luck, you just have to deal with it. Now you just have to worry about not misclicking on something! What an improvement! 👍 

#### Add Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/voucher_view2.PNG?raw=true)

This is the dialog which comes up when you are adding a voucher. In order to generate a code string, you have to specify the length of the id first before clicking on the generate button.

As said previously, the description is COMPULSORY because of reasons. It is recommended that you don't bother using this feature unless you are as crazy as me. Use the generate function instead you crazy man! 👎 

#### Generate Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/voucher_view3.PNG?raw=true)

This is the dialog which comes up when you clicked on the generate button. It asks for two inputs, the "id length" and the "amount generated". The "id length" indicates the amount of characters inside the id of each voucher and the "amount generated" indicates how many vouchers you want to produce. When generated, it creates blank vouchers for you to edit or distribute descriptions to. It's definitely A LOT faster than adding everything manually! 👍 

#### Edit Display
![](https://github.com/chrisrabe/Voucher_Generator/blob/master/wiki_resources/guide_images/v1.0.0/voucher_view4.PNG?raw=true)

This dialog comes up when you clicked on a voucher and then clicked on the edit button. It simply asks you for a description to enter. Please note that you HAVE to select the voucher you want to edit first in order to edit that specific voucher.
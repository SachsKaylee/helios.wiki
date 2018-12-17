# Adjusting Helios to your Corporate Identity

Including certain elements of your brand can be an important factor on websites. There are a few ways to tweak Helios to your own corporate identity.

## Logos

Navigate to `/static/content/system/`. This folder contains all default system logos used by Helios. The following files are used:

* `default-avatar.png` - If your users do not manually upload their own avatar, this avatar is used instead.
* `favicon.ico` - The icon of your website. Displayed by browsers in the tab title.
* `logo.png` - The logo of your website. Displayed in the site header.
* `logo-???x???.png` - The logo of your website in different resolutions. Required for mobile devices.

## Style

You can also insert your own SASS(like CSS, just with a different syntax) into `config/style.sass`. You can either manually craft one or pick one from https://jenil.github.io/bulmaswatch/, convert its CSS to SASS using http://css2sass.herokuapp.com/ and call it a day.
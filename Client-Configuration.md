# The Helios Client-Side configuration file.

This configuration file can be found under `/src/config/client.js`(Does not exist by default, but `/src/config/client.example.js` can be copied as a good starting point). If you are following along with the Getting Started tutorial simply go ahead and type this:

```
$ cp src/config/client.example.js src/config/client.js
$ code src/config/client.js
```

This will fire up [Visual Studio Code](https://code.visualstudio.com/) and let you edit the configuration file. 

Let's go through all available options. It's important that you actually look through all of them, since your website **will not work** if you do not adjust some of them.

## title

```js
title: "Helios"
```

This is the title of your website. Try to enter a short name here since it will be inserted all over the place.

## description

```js
description: "A minimalistic CMS using Node.js and React."
```

Since I told you to keep it short on the title, this is where you can go wild(Well, not too wild, try not to go over 250 characters). Tell a story what your website is about.

This will be displayed in search results, social shares and the footer of your website.

## topics

```js
topics: ["helios", "cms", "react", "node.js"]
```

Some nice keywords for Search Engines. Don't try to fool them, they are quite clever.

## domains

```js
domains: ["example.com", "www.example.com"]
```

The first really, really important option. Pay attention here!

This list of domains are the domains your website is hosted on. The first domain is your primary domain(=the one links should use). No worries if you only have one domain to enter here, that's probably the most common case.

### Internet Websites

Now, the next important thing with these domains is that **if** your website is facing the internet this *address must actually resolve to your website*. This is required in order to correctly generate a SSL certificate for your website.

### Intranet Websites

**If** you website does not face the internet you need to manually issue a certificate and make sure that the *domain entered here matches the one the certificate has been issued to*. Afterwards you need to import the certificate on all computers accessing the website(AD Group Policy, etc...).

## port

```js
port: {
  http: 80,
  https: 443
}
```

If you want to/need to use non standard ports you can adjust them here. I recommend leaving them at their default values unless you have a good reason not to.

Keep in mind that although we have specified a port for HTTP all the HTTP server does is redirect to the HTTPS server. If you want to disable the HTTP server entirely, set `http: null`.

## locale

```js
locale: require("../locale/en")
```

This setting allows you to set the language of your website. Simply replace `en` with the language of your choice. Currently the following languages are supported:

* en - English
* de - German

If you want to help translate Helios into your language take a look at [Translating Helios](../Translating-Helios).

## maxAvatarSize

```js
maxAvatarSize: 200 * 1024
```

A rather specific setting, that allows you to set the max file size of the user avatars your visitors may upload. Depending on your disc space you may want to set this value to a higher or lower value, or leave it at the default 200KiB.

## postsPerPage

```js
postsPerPage: 10
```

The amount of posts that are displayed per page. Set this value to a lower value to either save bandwidth or if your posts tend to be very long. Or increase it if you think that the default is too low.

## postsPerAboutPage

```js
postsPerAboutPage: 3
```

The amount of latest posts that are displayed on each user's about page. If is typically not required to show a large amount of posts here since they only really serve as an excerpt of this user's content. But feel free to adjust this value to your liking.

## hideLogInButton

```js
hideLogInButton: false
```

If set to true the "Log In" button in the upper right corner of the navigation will be hidden. This can be useful if you don't want to have any visual elements of the CMS itself in your UI. You can still access the log in form by manually navigating to the `/admin/account` page of your site.

## defaultTags

```js
defaultTags: ["uncategorized"]
```

It is possible to add tags to a post for categorization. All tags listed here will be prefilled into the tag list when creating a new post. Feel free to add more tags or even set this value to `defaultTags: []` to disable tag prefilling entirely.

## promptForNotificationsAfter

```js
promptForNotificationsAfter: 30000
```

You probably have seen almost every other website on the internet nagging you about how badly they want to send you notifications. Congratulations, your website will be one of them! With this setting you can tweak the milliseconds(yes, milliseconds, gotta get that timing right!) a user has to spend on your website after which they will be asked to enable notifications.

Setting a too low value results in a poor user experience as they haven't actually consumed any content yet. A too high value might cause them to already be gone again before they see the notification.

## promptForAddToHomeScreenAfter

```js
promptForAddToHomeScreenAfter: 10000
```

Users will also be asked to add the site to their home screen after a certain amount of time. Make sure to have some time in between the notification prompt and this one or you might overwhelm them with prompts.

## branding

```js
branding: true
```

Adds the "powered by Helios" branding. I'd really appreaciate if you'd leave it in. It does not make your website look less professional and helps me grow Helios.


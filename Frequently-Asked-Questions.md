##### Where can I see its status, or in what way it impacts network activity?

You can use this [testing utility](https://decentraleyes.org/test), Firefox's built-in network monitor ```CTRL```+```SHIFT```+```Q``` to see what's leaving your device, and the debugger ```CTRL```+```SHIFT```+```S``` to find and open injected files. By default, locally delivered files are marked with comments, and there's a counter (in preferences).

##### Why doesn't it deliver resources from CDNs I block using a different add-on?

Most content blockers do not block delivery networks by default, as doing so breaks pages. This extension works out of the box, unless it's asked to operate under strict blocking rules. Any policies set by other extensions are respected. As such, blocked resources will not be served locally.

Be sure to whitelist ```ajax.googleapis.com```, ```ajax.aspnetcdn.com```, ```ajax.microsoft.com```, ```cdnjs.cloudflare.com```, ```code.jquery.com```, ```cdn.jsdelivr.net```, ```yandex.st```, ```yastatic.net```, ```libs.baidu.com```, ```lib.sinaapp.com```, and ```upcdn.b0.upaiyun.com```.

If you're using uMatrix, Edit in and Commit these lines to My rules in the Dashboard:

```
* ajax.aspnetcdn.com script allow
* ajax.googleapis.com script allow
* ajax.microsoft.com script allow
* cdn.jsdelivr.net script allow
* cdnjs.cloudflare.com script allow
* code.jquery.com script allow
* lib.sinaapp.com script allow
* libs.baidu.com script allow
* upcdn.b0.upaiyun.com script allow
* yandex.st script allow
* yastatic.net script allow
```

*Note:* Decentraleyes currently only bundles scripts, and if you want other resources to load you need to change `script` in the above rules to `*` and disable *"Block requests for missing resources"* in the Decentraleyes preferences.  This will however result in network requests to these CDNs.

If you use uBlock<sub>0</sub> it shouldn't normally block these resources, but if you enable Advanced mode you might have a rule to block third-party scripts by default.  Unlike with uMatrix we can't whitelist only scripts for individual hosts, but you can still control whether other resources are loaded with *"Block requests for missing resources"* in the Decentraleyes preferences.  We also have the ability to let normal filtering take place as opposed to completely whitelisting everything from these domains:

```
* ajax.aspnetcdn.com * noop
* ajax.googleapis.com * noop
* ajax.microsoft.com * noop
* cdn.jsdelivr.net * noop
* cdnjs.cloudflare.com * noop
* code.jquery.com * noop
* lib.sinaapp.com * noop
* libs.baidu.com * noop
* upcdn.b0.upaiyun.com * noop
* yandex.st * noop
* yastatic.net * noop
```

With these rules, uBlock<sub>0</sub> in Advanced mode will behave as in "normal" mode for these particular CDNs, which is usually what you want, but if you prefer you can change `noop` above to `allow` to ensure nothing from Decentraleyes is blocked.

##### Can CDNs track me even though they do not place tracking cookies?

Absolutely. Requests to Content Delivery Networks contain the "Referer" HTTP header (originally a misspelling of referrer) that reveals what page you're visiting. Techniques like IP address tracking and [browser fingerprinting](https://panopticlick.eff.org/browser-uniqueness.pdf) can then be used to associate the aggregated data with your identity.

##### My browser caches downloaded CDN libraries, doesn't that protect my privacy?

Sadly, no. Even if the file in question is stored inside of your cache, your browser might still contact the referenced Content Delivery Network to check if the resource has been modified.

##### What does it do to protect me when it has no choice but to allow a request?

Even if a resource is not locally available, Decentraleyes offers improved protection by stripping optional headers from intercepted CDN-requests. This keeps specific data, such as what page you are on, from reaching delivery networks. Whitelisting a domain does not affect this measure.

##### Why am I receiving HTTPS Everywhere-related warnings on Chrome or Chromium?

They show up when both extensions are attempting to redirect a specific request. The race is always won by the most recently installed extension. This is why recent versions of Decentraleyes automatically set up secure connections when forced to let intercepted requests through.

This means that it's safe to disable HTTPS Everywhere for supported CDNs, as long as you're using Decentraleyes v1.3.7.1 (or higher). Doing so should prevent any further related conflicts and warnings. Just follow this [short guide](https://decentraleyes.org/configure-https-everywhere/) to configure your installation of HTTPS Everywhere.

##### Will it work well in combination with other privacy enhancing add-ons?

Decentraleyes was designed to complement all kinds of other privacy-enhancing extensions including, but definitely not limited to: BetterPrivacy, HTTPS Everywhere, NoScript Security Suite, Privacy Badger, RequestPolicy, Self-Destructing Cookies, uBlock Origin, and uMatrix.

*Are you having trouble using Decentraleyes alongside any of your other content blockers? Please read this [related answer](https://github.com/Synzvato/decentraleyes/wiki/Frequently-Asked-Questions#why-doesnt-it-deliver-resources-from-cdns-i-block-using-a-different-add-on), as it's very likely to contain the exact information you need.*
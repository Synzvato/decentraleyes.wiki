##### Where can I see its status, or in what way it impacts network activity?

You can use this [Testing Utility](https://decentraleyes.org/test), Firefox's built-in network monitor ```CTRL```+```SHIFT```+```Q``` to see what's leaving your device, and the debugger ```CTRL```+```SHIFT```+```S``` to find and open injected files. By default, locally delivered files are marked with comments, and there's a counter (in preferences).

##### Why doesn't it deliver resources from CDNs I block using a different add-on?

Once a different add-on cancels a request, there's nothing left for Decentraleyes to intercept. You can solve this by whitelisting the domains in question, and making Decentraleyes block requests for missing resources. This will all block traffic to supported CDNs.

Be sure to whitelist ```ajax.googleapis.com```, ```ajax.aspnetcdn.com```, ```ajax.microsoft.com```, ```cdnjs.cloudflare.com```, ```code.jquery.com```, ```cdn.jsdelivr.net```, ```yandex.st```, ```libs.baidu.com```, ```lib.sinaapp.com```, and ```upcdn.b0.upaiyun.com```.

##### Can CDNs track me even though they do not place tracking cookies?

Absolutely. Requests to content delivery networks contain a "Referer" HTTP header (originally a misspelling of referrer) that reveals what page you're visiting. Techniques like IP address tracking and [browser fingerprinting](https://panopticlick.eff.org/browser-uniqueness.pdf) can then be used to determine your identity.

##### My browser caches downloaded CDN libraries, doesn't that protect my privacy?

Sadly, no. Even if the file in question is stored inside your cache, your browser will still contact the delivery network to see if the resource has been modified. Decentraleyes solves this issue.

##### What does it do to protect me when it has no choice but to allow a request?

If a resource cannot be fetched locally and Decentraleyes is instructed to allow requests for any missing resources (default behaviour), it will at least clear out the request's "Referer" HTTP header before sending it off to the Content Delivery Network in question.

##### Will it work well in combination with other privacy enhancing add-ons?

Decentraleyes was designed to complement all sorts of other privacy enhancements including, but surely not limited to: BetterPrivacy, HTTPS Everywhere, NoScript Security Suite, Privacy Badger, RequestPolicy, Self-Destructing Cookies, uBlock Origin, and uMatrix.

*Are you having trouble using Decentraleyes alongside any of your other content blockers? Please read [this related answer](https://github.com/Synzvato/decentraleyes/wiki/Frequently-Asked-Questions#why-doesnt-it-deliver-resources-from-cdns-i-block-using-a-different-add-on), as it's very likely to contain the exact information you need.*
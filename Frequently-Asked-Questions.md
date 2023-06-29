Any frequently asked questions will be added and answered here. If there's an issue that keeps popping up, we'll add it here with a link to the answer.

# Index
- [What's with the new permissions?](#whats-with-the-new-permissions)
- [Can I use this on firefox mobile?](#can-i-use-this-on-firefox-mobile)

-----

## What's with the new permissions?
Blue Blocker [v0.3.0](https://github.com/kheina-com/Blue-Blocker/pull/143) was pushed to the Chrome Web Store on June 27th added the ability for other extensions to integrate with it, allowing those extensions to either [send additional users to Blue Blocker](https://github.com/kheina-com/Blue-Blocker/blob/e648c4704854785c6ea1d5f6ecc8e07ad9083e89/src/background/index.ts#L64-L91) or [have Blue Blocker send users to these extensions](https://github.com/kheina-com/Blue-Blocker/blob/e648c4704854785c6ea1d5f6ecc8e07ad9083e89/src/shared.ts#L505-L557).

In order to allow the user to [toggle these integrations on and off](https://github.com/kheina-com/Blue-Blocker/pull/143/commits/cbb0f44af259b6c7d2c1ab5698d14b74315dd624#diff-5c1d87873df53bb9b026f3d67a9a7414a6fad0811a52700b1077aecc93e4addaR57-R64), the [management api](https://developer.chrome.com/docs/extensions/reference/management/) was added as a permission in the [manifest](https://github.com/kheina-com/Blue-Blocker/pull/143/commits/15b821e24212d891c16eeec818f0bcc4fcfc4a0f#diff-c7a7a2623965c79d7ae68302c86163cb12a067a43756d8db6a213a316d39473aL25-R25), causing every user to get prompted to approve these new permissions.

Due to [user backlash](https://github.com/kheina-com/Blue-Blocker/issues/155) and, frankly, my not thinking things through regarding the [breadth of permissions](https://github.com/kheina-com/Blue-Blocker/issues/155#issuecomment-1609598343) or their [extremely vague descriptions](https://developer.chrome.com/docs/extensions/mv3/permission_warnings/#management), the [management permission was removed from the manifest](https://github.com/kheina-com/Blue-Blocker/pull/147/commits/a7a623562f82c0b8c50ba5d131e2ce510a374530#diff-c7a7a2623965c79d7ae68302c86163cb12a067a43756d8db6a213a316d39473aL25-R25) as fast as possible, and integration toggles were handled by instead [sending a test message](https://github.com/kheina-com/Blue-Blocker/pull/147/commits/9f6d54233ca7e14b098b7bf6cad457ec3a3a5368#diff-5c1d87873df53bb9b026f3d67a9a7414a6fad0811a52700b1077aecc93e4addaL208-R222).

These changes are reflected in [v0.3.1](https://github.com/kheina-com/Blue-Blocker/pull/147), though you may need to [reinstall the extension to avoid agreeing to the management permissions](https://github.com/kheina-com/Blue-Blocker/issues/155#issuecomment-1611881417).

The [issue](https://github.com/kheina-com/Blue-Blocker/issues/155) and [discussion](https://github.com/kheina-com/Blue-Blocker/discussions/154) regarding this change have both been pinned for transparency.

## Can I use this on firefox mobile?
kind of. the mainline firefox app doesn't have full addon support yet. [this answer](https://github.com/kheina-com/Blue-Blocker/issues/132#issuecomment-1595667378) has some alternatives that you can try.
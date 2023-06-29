Any frequently asked questions will be added and answered here. If there's an issue that keeps popping up, we'll add it here with a link to the answer.

# Index
- [What's with the new permissions?](#whats-with-the-new-permissions)
- [Can I use this on firefox mobile?](#can-i-use-this-on-firefox-mobile)

-----

## What's with the new permissions?
Blue Blocker [v0.3.0](https://github.com/kheina-com/Blue-Blocker/pull/143) was pushed to the Chrome Web Store on June 27th added the ability for other extensions to integrate with it, allowing those extensions to either [send additional users to Blue Blocker](https://github.com/kheina-com/Blue-Blocker/pull/143/files#diff-81eb772327ae14d98a807c91981d882a4a051c5352bdcffa18d7276aa254d729R64-R91) or [have Blue Blocker send users to these extensions](https://github.com/kheina-com/Blue-Blocker/pull/143/files#diff-3cc490302b79321eb38cc902ba2bc669600333b6e8428e4ac75981e3d5262550R505-R557).

In order to allow the user to [toggle these integrations on and off](https://github.com/kheina-com/Blue-Blocker/pull/143/files#diff-5c1d87873df53bb9b026f3d67a9a7414a6fad0811a52700b1077aecc93e4addaR61-R68), the [management api](https://developer.chrome.com/docs/extensions/reference/management/) was added as a permission in the [manifest](https://github.com/kheina-com/Blue-Blocker/pull/143/files#diff-c7a7a2623965c79d7ae68302c86163cb12a067a43756d8db6a213a316d39473aR25), causing every user to get prompted to approve these new permissions.

Due to [user backlash](https://github.com/kheina-com/Blue-Blocker/issues/155) and, frankly, my not thinking things through regarding the breadth of permissions or their [extremely vague descriptions](https://github.com/kheina-com/Blue-Blocker/issues/155#issuecomment-1609598343), the [management permission was removed from the manifest](https://github.com/kheina-com/Blue-Blocker/pull/147/files#diff-c7a7a2623965c79d7ae68302c86163cb12a067a43756d8db6a213a316d39473aL25-R25) as fast as possible, and integration toggles were handled by instead [sending a test message](https://github.com/kheina-com/Blue-Blocker/pull/147/files#diff-5c1d87873df53bb9b026f3d67a9a7414a6fad0811a52700b1077aecc93e4addaL61-R223).

These changes are reflected in [v0.3.1](https://github.com/kheina-com/Blue-Blocker/pull/147), though you may need to [uninstall and reinstall the extension to avoid agreeing to the management permissions](https://github.com/kheina-com/Blue-Blocker/issues/155#issuecomment-1611881417).

The [issue](https://github.com/kheina-com/Blue-Blocker/issues/155) and [discussion](https://github.com/kheina-com/Blue-Blocker/discussions/154) regarding this change have both been pinned for transparency.

## Can I use this on firefox mobile?
kind of. the mainline firefox app doesn't have full addon support yet. [this answer](https://github.com/kheina-com/Blue-Blocker/issues/132#issuecomment-1595667378) has some alternatives that you can try.
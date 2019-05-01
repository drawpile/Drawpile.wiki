Qt bugs and feature requests relevant to Drawpile:

 * [QTBUG-61707](https://bugreports.qt.io/browse/QTBUG-61707) hide automatic "show tab bar" view menu item on macOS
 * [QTBUG-61092](https://bugreports.qt.io/browse/QTBUG-61092) QTabBar close button disappears on macOS
 * [QTBUG-71778](https://bugreports.qt.io/browse/QTBUG-71778) performance regression on macOS (affects everything after Qt 5.9 up to 5.12.1, since last tried)

Other bugs:

 * [KDE Bug 405522](https://bugs.kde.org/show_bug.cgi?id=405522) KIconLoader ignores QIcon fallback search paths. This would let us use `QIcon::fromIconTheme` everywhere without explicitly giving the fallback icon every time.

Resolved bugs:

 * [QTBUG-65844](https://bugreports.qt.io/browse/QTBUG-65844) macdeployqt produced .dmg on High Sierra not working on El Capitan
 * [QTBUG-60437](https://bugreports.qt.io/browse/QTBUG-60437) add full-featured Windows Ink support: generate QTabletEvents (implemented in Qt 5.12, but still too buggy to use, apparently? In any case we're sticking with Krita's code for now.)

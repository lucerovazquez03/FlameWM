# X11 popup restack observation

Synthetic GTK window and desktop menu in a private 1600×900 Xvfb display with Composite, Damage and XFixes enabled. The screenshots are crops of the same menu rectangle. Baseline source was 2af3b05a; the candidate was 689cdcef. The installed FlameWM WM drove the isolated display. No real desktop content is included.

The initial images show the open menu. The raised images were captured after raising the application frame and then the menu. The raised crops were pixel-identical in this run. This run does not reproduce or prove the reported stale-backdrop behavior. The routing regression is verified separately by unit tests. Native compositor and hardware verification remain necessary.

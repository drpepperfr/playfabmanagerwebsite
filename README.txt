PLAYFAB MANAGER WEBSITE

Files:
- index.html: New public landing page with Home, Features, Future Projects,
  Terms of Service, Privacy Policy, and Support tabs.
- manager.html: Your existing functional PlayFab web manager, preserved.

DEPLOY:
1. Upload BOTH index.html and manager.html to the root of your
   drpepperfr/playfabmanager GitHub repository.
2. Keep your existing og-image.png in the repository root if you want to
   continue using it for Discord link previews. The new landing page currently
   uses its title/description metadata and does not require the image to work.
3. Open https://drpepperfr.github.io/playfabmanager/

BEFORE PUBLIC LAUNCH:
- Replace the support Discord invite/contact placeholders.
- Review the Terms and Privacy Policy. In particular, complete the section
  describing what the actual Discord bot collects, stores, logs, and retains.
- The Privacy Policy accurately calls out that the existing web manager can
  save PlayFab secret keys in browser localStorage in readable form when
  "Remember this title" is enabled, and that it uses CountAPI for stats.
- The Future Projects items are sample roadmap ideas; edit them to match your plans.

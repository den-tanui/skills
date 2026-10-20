# Publishing to the Marketplace

Read this when you are ready to ship a plugin publicly, or you have a monorepo holding several plugins.

1. **Create a public GitHub repository** with your plugin code
2. **Add the GitHub topic `herdr-plugin`** to the repository (Settings → Topics)
3. Users install with:

   ```bash
   herdr plugin install owner/repo[/subdir]
   ```

4. The marketplace index at <https://herdr.dev/plugins/> refreshes every 30 minutes
   and discovers repositories with the `herdr-plugin` topic automatically

**For multi-plugin repos** (a monorepo with several plugins in subdirectories):

```bash
herdr plugin install owner/repo/subdir-1
herdr plugin install owner/repo/subdir-2
```

The [example cookbook repo](https://github.com/ogulcancelik/herdr-plugin-examples) demonstrates
this pattern.

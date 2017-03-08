## Deploy Wiki locally
> Tested to work on CentOS 6.5 and RedHat 6.6

1. Install [Gollum][GollumWebsite], a simple wiki system built on top of Git.
  - Requires `ruby` >= 1.9.2 and `git` to be installed on the machine
2. Install GitHub Flavored Markdown `gem install github-markdown`
3. Run `gollum` at the wiki project root

```shell
# For editable deployment
# NOTE: Edits MUST to be pushed upstream manually using git
gollum --user-icons gravatar

# For read-only deployement
gollum --no-edit --no-live-preview --user-icons gravatar
```






[GollumWebsite]: https://github.com/gollum/gollum

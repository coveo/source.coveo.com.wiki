## Getting started

In order to create a post, you need a GitHub account. If you don't have that, [create one](https://github.com/join)!

Once you have your account, you should poke us on #technical_blog to ensure that you are invited to the [Coveo](https://github.com/Coveo) GitHub organization.

After that, all you need is to [fork this repo](https://github.com/Coveo/coveo.github.io/fork)!

## Creating a blog post

Create a new .md file under the `_posts` folder.

Your file **must** begin with the following header:

```
---
layout: post

title: "POST_TITLE"

tags: [Tag 1, Tag 2, Tag3]

author:
  name: FULL_NAME
  bio: JOB_TITLE
  twitter: TWITTER_HANDLE
  image: LINK_TO_IMAGE

---
```

Example:
```
---
layout: post

title: "Better unit test assertions in Java"

tags: [JavaScript Search Framework, Web Pages Connector, Jekyll]

author:
  name: Guillaume Simard
  bio: Team Lead, UA
  twitter: guisim
  image: guisim.jpg

---
```

If this is your first post, please make sure that your commit includes a picture of your face under `images/LINK_TO_IMAGE`. A 240x240 jpg seems to work well (it has to be square).

After this header, you can start writing your blog post!

The format used is [Markdown](http://en.wikipedia.org/wiki/Markdown). You can use GitHub's builtin Preview feature to see what your post might look like once it is pushed. 

You also **must** include the `<!-- more -->` tag within your blog post. The text before this separator will be used as an excerpt.

Once your blog post is written, your image is uploaded and both are commited to your fork, you must create a pull request.

When your pull request is merged within this repository, your blog post will be available on [source.coveo.com](http://source.coveo.com).
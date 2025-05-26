# API docs

The Lemvotes API is available at `https://lemvotes.org/api/v1/post`, `https://lemvotes.org/api/v1/comment` and so on. In this guide I will be referring to the API routes simply as `/api/v1/whatever`.

## Comment votes

To get a comment's votes, you can call the API at `/api/v1/comment` and provide a `q` parameter, like so: <https://lemvotes.org/api/v1/comment?q=https://reddthat.com/comment/19025692>. The comment's URL can alternatively look like this: <https://lemmy.world/post/29753518/17085758> The response will look like this:

```
{"likes":[{"score":1,"published":"2025-05-26T18:46:11.165Z","person":{"name":"lilsolar","instance":{"domain":"sh.itjust.works"}}},{"score":1,"published":"2025-05-26T18:43:52.661Z","person":{"name":"Czombolero","instance":{"domain":"lemmy.world"}}},{"score":1,"published":"2025-05-26T18:43:49.160Z","person":{"name":"ignotum","instance":{"domain":"lemmy.world"}}},{"score":1,"published":"2025-05-26T18:43:16.256Z","person":{"name":"WorldsDumbestMan","instance":{"domain":"lemmy.today"}}},{"score":1,"published":"2025-05-26T18:22:00.316Z","person":{"name":"Spacehooks","instance":{"domain":"reddthat.com"}}}],"apId":"https://reddthat.com/comment/19025692"}
```

`apId` is the original URL of the comment (from the poster's instance).

Note that the comment's URL doesn't have to be from the commenter's instance.

## Post votes

The API for getting a post's votes is very similar to the one described above. Call the api at `/api/v1/post?q=https://lemmy.world/post/30295237`, like so <https://lemvotes.org/api/v1/post?q=https://lemmy.world/post/30295237>. The response will look like this:

```
{"likes":[{"score":1,"published":"2025-05-26T19:06:26.001Z","person":{"name":"Azathoth","instance":{"domain":"fedia.io"}}},{"score":1,"published":"2025-05-26T19:06:23.198Z","person":{"name":"yesman","instance":{"domain":"lemmy.world"}}},{"score":1,"published":"2025-05-26T19:04:34.718Z","person":{"name":"Nomad","instance":{"domain":"infosec.pub"}}},{"score":1,"published":"2025-05-26T19:01:40.269Z","person":{"name":"HaveYouPaidYourDues","instance":{"domain":"lemmy.world"}}},{"score":1,"published":"2025-05-26T19:01:03.799Z","person":{"name":"Viking_Hippie","instance":{"domain":"lemmy.dbzer0.com"}}}],"apId":"https://lemmy.dbzer0.com/post/45216425"}
```

Once again, the post URL doesn't have to be from the poster's instance.

## User votes

### Comment votes

Call the API at `/api/v1/user/comments?q=username` to get the votes of a user on a comment. Here's an example: <https://lemvotes.org/api/v1/user/comments?q=lena@gregtech.eu>

### Post votes

The API for getting votes on a post is very similar to the one for comments. Call it at `/api/v1/user/posts?q=username`. Here's an example: <https://lemvotes.org/api/v1/user/posts?q=lena@gregtech.eu>.

### Total votes

To get the amount of votes a user has cast, call the API at `/api/v1/user/posts?q=username`. Here's an example: <https://lemvotes.org/api/v1/user/voteCount?q=lena@gregtech.eu>. It will return the data like this: `{"voteCount":8265}`

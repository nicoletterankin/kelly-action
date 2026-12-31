# Kelly Code Review (GitHub Action, not available right now)

This Action sent a pull request's diff to the Kelly Intelligence API at `api.thedailylesson.com` and posted the reply as a review comment.

That API returns HTTP 404 on every path now (checked December 31, 2026), so this Action cannot review pull requests. If one of your workflows uses `nicoletterankin/kelly-action`, take that step out for now. It will not produce a review.

The inputs and outputs are described in [`action.yml`](action.yml). The code stays here for reference, under the [MIT license](LICENSE).

Our live developer API is Word Orb. Its docs are at [wordorb.ai/docs](https://wordorb.ai/docs).

Lesson of the Day, PBC is a California Public Benefit Corporation based in Malibu, California.

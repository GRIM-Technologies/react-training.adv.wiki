On the page `/optimistic-updates` in our application, we see a list of posts. When we press "Delete" on one of these posts, the deletion takes some time to be completed. This makes the UI feel slow!

If we assume that the API call that deletes a post _will_ succeed, we can implement an optimistic state update with the `useOptimistic` hook, in combination with the `useTransition` hook that we are now familiar with.

- [useOptimistic](https://react.dev/reference/react/useOptimistic)
- [useTransition](https://react.dev/reference/react/useTransition)

---

## Task

Implement the `useOptimistic` hook in this example, so that the post we're trying to delete is removed immediately from the UI.

If the API call (mock function `deletePost`) completes (promise resolves), the list as it looks after the API call is completed, should be rendered.

If the API call fails (`deletePost` promise rejects), then the post that we tried to delete should be re-added.

_Note that if we're not using what React calls "Server actions" or "form actions", we must label our optimistic updates as transitions using `startTransition`._ 
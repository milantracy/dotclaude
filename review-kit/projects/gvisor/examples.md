# gVisor review comment examples

Read by the coordinator before it drafts the "Review comments" section of a
pr-review report. These are short paraphrases of upstream reviews by a gVisor
maintainer (the PR numbers are for reference). Copy the shape, not the
words: the severity label and a bold claim, the mechanism and trigger with real values, what Linux
or the invariant requires, then one clear ask that reuses an existing path.

## Top-level comments

> The AIO syscall suite passed on native Linux and systrap, including the
> systrap save/restore variant. I found two mapping lifecycle issues outside
> those cases.

> I verified the three earlier fixes on this revision. The remaining finding
> concerns numeric owners in iptables rules.

## Inline: restore ordering (#17256)

> `Blocking:` **Arm the reassembly timer after the clocks are set.** With an incomplete
> IP reassembly, `Job.Restore` reads `NowMonotonic` here. In runsc the stack
> clock is `kernel.Timekeeper`, whose `GetTime` waits for `SetClocks`.
> `Kernel.LoadFrom` calls `SetClocks` only after `state.Load` returns, and
> this hook runs inside `state.Load`, so restore never finishes.
>
> Please rebuild the accounting during load and arm the timer in the
> post-clock phase. The multicast `RouteTable.afterLoad` has the same order.

## Inline: behavior that existing callers see (#17256)

> `Blocking:` **Keep `EOPNOTSUPP` for route metrics the stack can't apply.**
> `ip route add … advmss 1200` now gets a success reply, but this `continue`
> drops `RTAX_ADVMSS`: the route dump omits it and TCP still advertises the
> MSS from the route MTU. Before this PR the request returned `EOPNOTSUPP`,
> so the route manager could detect that its setting didn't apply.
>
> Please keep that error for settings the stack can't apply.

## Inline: retry after a partial failure (#16368)

> `Blocking:` **Check recoverable errors before creating the child filestores.** On
> systrap with a writable root, a start without `--image-path` fails as
> expected. A retry with a valid checkpoint then fails with `already has a
> filestore file`, because the first attempt already created the same
> `O_EXCL` file.
>
> Please run these checks before the filestores are created. A later CLI
> call has only the persisted container state, so it can't clean up.

## Inline: Sentry-to-host boundary (#16368)

> `Blocking:` **Bound the host-side read of the restore diagnostic.** The
> Sentry holds a writable FD for this record, so the sandbox controls its
> length. `os.ReadFile` allocates that whole length in the host `runsc`
> process.
>
> Please enforce a small protocol limit while reading, and return an error
> for a longer record.

## Inline: a test that can't see the bug (#17256)

> `Blocking:` **Read the counter before the NDP reply.** As written, both packets have
> reached TAP when the counter is checked, so the earlier link-time
> accounting bug would also pass. Moving only the read passes on native
> Linux 7.0 and on systrap. Also, the helper returns zero for a missing
> `Udp6OutDatagrams`, so the "unchanged" assertions can pass without reading
> the counter.
>
> Please read the counter right after `send()`, and report a missing row as
> a read failure.

## Inline: design (#17766)

> `Minor:` **Fold this into `Collect()` instead of adding a second collector.** Remove
> the `len(uverbs) == 0` early return. Build the RDMA devices only when
> `uverbs` is not empty, and always collect the GPU leaves and NUMA. Then the
> `readConfig` parameter of `pciNodes()` goes away too.
>
> If VFIO-bound GPUs are a problem for the class scan, they are also a
> problem for RDMA sandboxes, which scan the same GPUs. So please change the
> selection for both, rather than keep two policies.

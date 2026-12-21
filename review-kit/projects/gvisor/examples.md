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

## Inline: save/restore with lazy loading (#15721)

> `Blocking:` **Preserve `MADV_DONTNEED` on cold anonymous huge pages.**
> After a lazy `WaitRestore()` succeeds, an application can discard part of
> a cold huge page that it owns. `MemoryManager.Decommit` keeps the PMA and
> calls `MemoryFile.Decommit`, which zeroes the range but leaves it in
> `amfl.unloaded`. On the next fault, the loader reads the pre-discard
> checkpoint bytes back into a range that the application expects to be
> zero. Eager restore has drained those reads before `WaitRestore()`
> returns.
>
> Could the partial-huge-page path fall back to the existing unmap/`DecRef`
> path while the MemoryFile is loading? That path already handles
> outstanding page reads.

## Inline: behavior that existing callers see (#16368)

> `Blocking:` **Keep `runsc update` working for running containers.**
> Writing `cpu.max.burst` last also changes updates for ordinary running
> containers. With `cpu.max` at `100000 100000` and a burst of `50000`, an
> update to `25000 100000` and a burst of `10000` is valid, but Linux
> rejects the quota write while the old burst is still `50000`. The old map
> order could apply the burst first; this order fails every time.
>
> Could the deferred-restore rollback stay local to that path, or could the
> shared setter lower the burst before it lowers the quota?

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

## Inline: a test that can't see the bug (#16368)

> `Blocking:` **Let the runtime set the lifecycle quota; don't write
> `cpu.max` in the test.** This write masks what `sb.Update` does while
> the restore waits. `cgroupResources` applies the updated application
> quota (`50000 100000`), and nothing puts the lifecycle quota back before
> the last child loads the kernel. Without the manual write, restore runs
> at 0.5 CPU instead of the configured 2 CPUs.
>
> Please have the runtime apply the lifecycle quota while restore is
> pending, then assert `200000 100000` here.

## Inline: design (#17766)

> `Minor:` **Fold this into `Collect()` instead of adding a second collector.** Remove
> the `len(uverbs) == 0` early return. Build the RDMA devices only when
> `uverbs` is not empty, and always collect the GPU leaves and NUMA. Then the
> `readConfig` parameter of `pciNodes()` goes away too.
>
> If VFIO-bound GPUs are a problem for the class scan, they are also a
> problem for RDMA sandboxes, which scan the same GPUs. So please change the
> selection for both, rather than keep two policies.

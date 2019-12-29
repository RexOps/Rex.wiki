# Rex branching history

The history of different branching models around Rex roughly looks like this:

## Before 0.49

Initially there was a `development` branch where development happened, and
there were also version branches per release to prepare a given release.
Normally the `development` branch was merged back into `master` upon release,
so normally `master` HEAD was at "least released".

The default branch was `master` though, so contributions were opened against
master, and thus were merged there. Because of that, `master` was regularly
merged into `development` branch after contributions.

## Around 0.49.1

All the above means, the development workflow was quite tedious, confusing and
error prone, so the decision shortly before 0.49.1 was to simplify it.

This meant using a single `master` branch, with the development happening there
(sometimes directly, sometimes via PRs), and use git tags to mark a release.

## Between 1.3.3 and 1.4.0

For a long while, the branching model worked well. Between 1.3.3 and 1.4.0, a
branch called `1.4rc` was created for some reason to collect all the changes
going into 1.4.0, and then many changes later 1.4.0 was tagged in this branch
as well.

In this period, the time between releases also increased considerably from a
few weeks to a whopping ~7 months between 1.3.3 and 1.4.0.

## From 1.4.0

At that point, every change was merged back into master, `1.4rc` was renamed to
`development` again, and it was announced as default branch for the repo as
well.

I believe the idea was to collect "all the new stuff for v2.0.0" there, but in
practice, nothing breaking has happened there, so the next release, 1.4.1 was
tagged from it too (and which took ~4 months to reach).

## From 1.4.1

With the "v2" development happening in the `development` branch, at a quite
slow pace, there was a need to still be able to release v1 versions, so right
after 1.4.1, a new `development-1.x` branch was created for this purpose.

In practice, `development` branch was practically abandoned, PRs were merged
into `development-1.x`, and eventually, 1.5.0 was tagged there too (taking ~7
months again).

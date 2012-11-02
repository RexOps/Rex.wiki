=pod

These things are new in (R)?ex Version 0.34. Download (R)?ex here: http://rexify.org/.

!!! This version isn't released yet !!!

=head1 General

=over 4

=item *

Enhanced I<lookup_file> function. Comments (#) and empty lines are now skipped. (chenryn)

=item *

get_network_devices now detects ppp devices (under linux). (bokutin)

=item *

Fixed pkg_info execution on FreeBSD (bokutin)

=item *

Set $? to match effective command return value (joris)

=item *

If a task is defined multiple times it will now print out a warning.

=item *

Fixed mount bug #75

=item *

Fixed Redhat Repo bug #73

=back
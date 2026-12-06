ViciBox 13
==========

This section contains bug fixes, errata, and patch notes related to the ViciBox v.13 releases. You only need to run the fixes that apply to your version or newer. For example, if you are running ViciBox v.13.1.0, you only need to run the fixes for v.13.1.0 and later, not the fixes for the v.13.0.0 pre-releases.

Most fixes reach ViciBox |release| as package updates, so keep the server updated (see :ref:`updates`). The fixes below need to be applied by hand.

.. _bugfix-binlog-purge:

Binary Logs Never Expire
------------------------
ViciBox v.13.0.0 on every database server (single-server installs, cluster master databases, and replicas)

The MariaDB binary logs in ``/var/lib/mysql/mysql-bin.*`` are never deleted, even though ``expire_logs_days = 3`` is set in ``/etc/my.cnf.d/replication.cnf``. A busy ViciDial database writes about 1 GB of binary logs a day, so the ``/`` partition slowly fills up until MariaDB stops.

Starting with MariaDB 11.4, binary logs are only purged automatically after at least ``slave_connections_needed_for_purge`` replicas have read them. The default is ``1``, so a database server with no replica connected never purges its binary logs. A master database whose replica is down or disconnected stops purging as well. ViciBox 13 ships MariaDB 11.8 or 12.3, so every ViciBox 13 database server has this issue.

The fix sets ``slave_connections_needed_for_purge`` to ``0``, so binary logs are purged after 3 days whether or not a replica has read them. This is how MariaDB behaved before 11.4. A replica that is offline for more than 3 days will have to be re-seeded from a fresh database dump, as with earlier ViciBox releases.

To check whether a server is affected, log in as the ``root`` user and run this command at the **#** command prompt. If it prints ``1``, apply the fix.

.. code-block:: console

   mariadb -N -e "SELECT @@slave_connections_needed_for_purge"

To apply the fix, run these commands as ``root``. The first command adds the setting to ``replication.cnf`` so it remains in effect after MariaDB restarts. The second command applies it to the running server without a restart and deletes any binary logs older than 3 days right away.

.. code-block:: console

   grep -q slave_connections_needed_for_purge /etc/my.cnf.d/replication.cnf || \
     sed -i '/^expire_logs_days/a loose-slave_connections_needed_for_purge = 0' \
     /etc/my.cnf.d/replication.cnf
   mariadb -e "SET GLOBAL slave_connections_needed_for_purge = 0; FLUSH BINARY LOGS;"

To confirm the fix, run this command. Only the binary logs from the last 3 days should be listed.

.. code-block:: console

   ls -lh /var/lib/mysql/mysql-bin.*

Thanks to Callcrazy from the ViciDial forums for reporting this issue and tracking down the cause.

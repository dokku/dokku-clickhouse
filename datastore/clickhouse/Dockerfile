FROM clickhouse/clickhouse-server:26.12.4.14

# the image ships no shell since 26.12. The commands that still need one get a
# static busybox: user create and change, which keep a password out of argv,
# reset, which re-runs a database's own SHOW CREATE, and the export and import
# scripts. Dependabot only follows the FROM line, so this tag is bumped by hand.
COPY --from=busybox:1.38.0-musl /bin/busybox /bin/busybox
RUN ["/bin/busybox", "--install", "-s", "/bin"]

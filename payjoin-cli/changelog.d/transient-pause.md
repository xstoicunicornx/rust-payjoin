- A v2 session that hits a transient error no longer retries every 5
  seconds. It stops, prints the error, and says to try again later with
  `payjoin-cli resume --session-id <id>` or to cancel with
  `payjoin-cli cancel <id>`. This covers a transient error from the
  directory and a request that failed through every relay, which used to
  end the run with an error. Stopping this way is not an error: `send`,
  `receive` and `resume` exit successfully, and the session stays open.

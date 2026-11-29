# aequivia-sarif-test

A test fixture, not a product. `index.html` holds deliberate accessibility barriers on known
lines. Aequivia scans it, writes the results as SARIF 2.1.0, and uploads them to this
repository's code scanning, to check that each alert lands on the line that causes it.

See the **Security → Code scanning** tab for the uploaded results.

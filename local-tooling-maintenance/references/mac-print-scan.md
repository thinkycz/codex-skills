# Mac printer and scanner setup

- Identify exact hardware, host architecture, macOS version, connection and the requested print/scan functions. Inspect existing queues and supported drivers before changes. For a third-party package, review its provenance, installation actions and filter architecture before a scoped install.
- Verify USB or network detection, print queue state and logs. If a job is accepted but the device produces a blank, corrupt or missing page, follow the print path through the queue, selected driver and raster/filter output. Use a minimal test pattern and preserve unrelated queues.
- Verify a physical page with legible output and the requested size or settings. Use a concise user confirmation when only the user can see the page. Verify scanning independently by capturing and opening a scan from the intended app when scanning is in scope. Record which checks were completed.

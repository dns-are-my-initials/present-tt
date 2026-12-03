- `metrics.json`: LibreLane metrics of the final run (all corners).
- `rtl_run.log`, `gl_run_vulkos.log`: cocotb on the RTL and on the post-layout netlist (these logs were
  saved before the 11th test, minimum strobe timing, was added; the 11-test suite in `test/` passes 11/11).
- `gl_sabotaged_xnor.log`: one XOR cell replaced by an XNOR in the netlist; 9 of 10 tests fail (only
  `test_reset_state`, which runs no encryption, passes).
- `clock_sweep_slack.png`, `clock_sweep_power.png`: clock-period sweep, 10 to 25 ns.

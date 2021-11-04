Scarab supports simulation using execution traces that can be generated once using a PIN tool. The trace frontend is generally much faster than the default execution-driven PIN frontend, but it does not support simulation on the wrongpath. After each branch misprediction, the pipeline frontend simply stalls until the branch resolves.

## Compiling the trace generator PIN tools

```
export PIN_ROOT=/path/to/pin/root/directory
cd scarab/src/pin/pin_trace
make
```

## Generating an instruction trace

Now, you can generate a trace for a pinball by running the PIN tool using normal pinball replay commands. The only knob specific to this PIN tool is "-o" which determines the output path for the generated trace. Note that the trace files are compressed using bzip2, so the default file extension for a trace is .bz2.  For example:

```
$PIN_ROOT/pin -xyzzy -reserve_memory /pinball_directory/pinball.address -t /path/to/scarab/src/pin/pin_trace/obj-intel64/gen_trace.so -replay -replay:basename /pinball_directory/pinball -o /path/to/output/trace.bz2 -- $PIN_ROOT/extras/pinplay/bin/intel64/nullapp
```

Right now, the tool does not support fast-forwarding to an instruction count or generating a trace for only a limited instruction count. So, if you do not have access to pinballs, you need to add that support first. You can either do this manually, or simply use the controller library distributed by PIN. You can refer to the source code and the makefile of the checkpoint creator pintool (scarab/utils/checkpoint/creator/create_checkpoint.cpp) for reference.

## Running Scarab using a trace

The launcher scripts in the bin directory currently do not support the trace frontend, so you should run the scarab binary directly. Here are the following arguments that you need to pass:

```
--frontend trace                       # enables the trace frontend
--fetch_off_path_ops 0                 # Fetching off path ops should be turned off
--cbp_trace_r0 /path/to/trace.bz2    
```

For example:
```
./scarab --frontend trace --fetch_off_path_ops 0 --cbp_trace_r0 /path/to/trace.bz2
```

For multi-core runs, you need to set the number of cores using `--num_cores` and set `--cbp_trace_r[core_id]` for each core.

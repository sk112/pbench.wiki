These steps were written using an Apple Silicon Mac running OS X. For other environments, download the appropriate file, and adapt the example commands shown to your environment. 

To install PBench, follow these steps. 

1. Download the latest release of the compiled executable PBench file from [PBench Releases](https://github.com/prestodb/pbench/releases). 

   This link is deliberately the upstream `prestodb/pbench` repository: this fork publishes no release binaries of its own, so a release download will not include anything added here. Build from source (`make`) to get this fork's code. 

   For an Apple Silicon system, download `pbench_darwin_arm64.tar.gz`.

2. (OS X only) Run the following command:  

   `xattr -d com.apple.quarantine pbench_darwin_arm64.tar.gz`

3. Extract the file from the tarball. 

   `tar -xf pbench_darwin_arm64.tar.gz`

**_NOTE:_**  
The released binaries do not include the optional features that live behind build tags — the Snowflake engine and run recorder (`snowflake`) and the InfluxDB run recorder (`influx`). To use those, build from source with `make TAGS=snowflake` or `make TAGS=influx,snowflake`. See [Build Tags](Development#build-tags).

To configure PBench, see [Configuring PBench](Configuring-PBench).
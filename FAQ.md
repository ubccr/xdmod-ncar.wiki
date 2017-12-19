# 1. What is delivered in the xdmod-ncar module?

The xdmod-ncar is an Open XDMoD module that delivers a customized Open XDMoD SUPReMM module dataset mapping file. This custom mapping file supports the Ganglia data that is generated on several NCAR supercomputing resources. This mapping is intended to be used instead of the default dataset mapping file that comes with the Open XDMoD SUPReMM module. The dataset mapping file contains the instructions for interpreting the job summary JSON data (stored in MongoDB) and is used
in the ETL process that ingests the JSON data from MongoDB into the Open XDMoD datawarehouse.

# 2. Why was it created? What problem does it solve?

It was created because the NCAR resources record performance data using Ganglia rather than PCP. This Ganglia data is converted to PCP format for processing using the SUPReMM summarization tools, but the data semantics are not completely identical to the data that would be collected on a system that uses PCP directly. The [Job summarization software](https://github.com/ubccr/supremm/) is able to process the Ganglia-converted PCP data, but the resultant
job summary records do not contain the same data as the data generated directly from the recommended PCP metrics. For example, the recommended data collected by PCP includes the CPU usage of all of the individual CPU cores on the compute nodes but the Ganglia tools only collect the overall average CPU for the entire node. Another example is that the recommended PCP collection includes the per-numa-device memory metrics, but Ganglia data only includes the per-compute node memory metrics. 

# 3. What are the dependencies of the module?

The module dependencies are listed as required dependencies in the RPM spec file. The RPM will therefore not install without them. 

---
xCard:
  card_type: dataset
supports_discoverability: "Yes"
supports_accessibility: "Yes"
supports_interoperability: "Yes"
supports_reusability: "Yes"
supports_governed_use: "Yes"
supports_ai_usability: "Yes"
discoverability:
  datacard:
    template_version: "2.0.0"
    datacard_version: "1.0.2"
    filename: "genesis_datacard_dataset_for_investigating_anomalies_in_compute_clusters.md"
    language: "en"
    id:
      type: local
      value: dataset-for-investigating-anomalies-in-compute-clusters-datacard
    sensitivity:
      overall_sensitivity: Public
      source_marking_string: not_applicable
      source_marking_scheme: "None"
      classified_status: "No"
      cui_status: "No"
      ucni_status: "No"
    creation_method: Hybrid
    created_date: "2026-11-30"
    updated_date: "2026-12-01"
    change_log:
      - change_date: "2026-11-30"
        datacard_version: "1.0.0"
        summary: "Initial creation. Drafted by Claude Code v2.1.322 (model Claude Sonnet 5.5) from the Zenodo record, the arXiv technical report, and answers from the datacard's human reviewer; reviewed by Diana McSpadden."
      - change_date: "2026-12-01"
        datacard_version: "1.0.1"
        summary: "Reviewer additions and corrections: funding (LDRD, DOE Office of Science), maintainer, governance values, related software, and per-column and per-metric features from example files. Corrected CPU values to cumulative counters and corrected the hostname statement."
      - change_date: "2026-12-01"
        datacard_version: "1.0.2"
        summary: "Examined all four Slurm files: added ranges for idle and other, same 16 status values, sampling interval observed, hostnames confirmed publishable."
    created_by:
      - contribution_date: "2026-11-30"
        description: "Initial author of the written data card: Claude Code v2.1.322 running Claude Sonnet 5.5. Drafted the card from the Zenodo record, the arXiv technical report and reviewer answers."
        creator:
          ai_model:
            name: "Claude Code v2.1.322 (Sonnet 5.5)"
            version: "5.5"
            accessed_date: "2026-11-30"
            identifier:
              type: local
              value: claude-sonnet-5-5
            relationship: generates
      - contribution_date: "2026-12-01"
        description: "Human reviewer of the data card; supplied and confirmed all author-provided values."
        creator:
          person:
            given_name: Diana
            family_name: McSpadden
            orcid: https://orcid.org/0000-0002-8520-1631
            email: dianam@jlab.org
            affiliation:
              name: Thomas Jefferson National Accelerator Facility
              ror_id: https://ror.org/02vwzrd76
            role: [Data_Curator]
  identification:
    name: "Dataset for Investigating Anomalies in Compute Clusters"
    project: "Digital twin of a compute cluster"
    version: "1.0.0"
    primary_id:
      type: doi
      value: "10.5281/zenodo.10058230"
    additional_ids:
      - type: doi
        value: "10.5281/zenodo.10058229"
  dataset_description:
    science_domain: ["Mathematics and Computing"]
    dataset_summary: "Prometheus time-series metrics (CPU, disk, memory and Slurm) from 332 compute nodes of the Thomas Jefferson National Accelerator Facility (JLab) computing cluster, collected May 19-23, 2023. May 19-22 reflects normal cluster behavior and May 23 includes an anomalous event; the data is unlabeled and suited to unsupervised anomaly detection."
    purpose: "Collected to support development of a digital twin of a compute cluster, and to enable research on detecting anomalous events in batch clusters with unsupervised machine learning."
    collection_methodology: "A Prometheus server scraped node_exporter and a Slurm exporter on the Jefferson Lab Computing Cluster (called the JLab batch cluster in the technical report). Per the technical report, Slurm metrics were targeted every 30 seconds and all other metrics once a minute; samples can be missing when hosts or exporters were down or slow to respond."
    data_characteristics: "One tar archive (acc_202305_19to23.tar, 23,279,759,360 bytes) holding 216 gzip-compressed CSV files in four directories: cpu_data (115), disk_data (44), memory_data (53) and slurm_data (4). The report describes 8 CPU, 11 disk, 47 memory and 22 Slurm metrics, five distinct hardware configurations, over one million records and more than 180 GB of raw data."
    limitations: "Unlabeled: the affected nodes and the exact start and end of the May 23 anomaly are unknown, and its cause is not documented. Covers one cluster over five days. During the study time period only five hardware configurations were in use."
    tags:
      project: "Digital twin of a compute cluster"
      object_type: Dataset
    task_category:
      - anomaly detection
      - time-series analysis
    task_subcategory:
      - unsupervised learning
    keywords:
      - HPC
      - machine learning
      - anomaly
      - digital twin
      - compute cluster
      - CPU
      - disk
      - memory
      - slurm
  product_type: "Dataset"
  release_status: Published
  dataset_publisher:
    name: Zenodo
    description: "General-purpose open research data repository operated by CERN."
  contact:
    - person:
        given_name: Diana
        family_name: McSpadden
        orcid: https://orcid.org/0000-0002-8520-1631
        email: dianam@jlab.org
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
  authors:
    - person:
        given_name: Diana
        family_name: McSpadden
        orcid: https://orcid.org/0000-0002-8520-1631
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Data_Curator]
    - person:
        given_name: Yasir
        family_name: Alanazi
        orcid: https://orcid.org/0000-0002-4677-5018
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Researcher]
    - person:
        given_name: Bryan
        family_name: Hess
        orcid: https://orcid.org/0000-0003-3391-7045
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Project_Leader, Supervision]
    - person:
        given_name: Laura
        family_name: Hild
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Investigation]
    - person:
        given_name: Mark
        family_name: Jones
        orcid: https://orcid.org/0009-0007-4978-0035
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Investigation, Data_Curator]
    - person:
        given_name: Yiyang
        family_name: Lu
        orcid: https://orcid.org/0009-0004-7204-8772
        affiliation:
          name: William & Mary
          ror_id: https://ror.org/03hsf0573
        role: [Researcher]
    - person:
        given_name: Ahmed
        family_name: Mohammed
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Researcher]
    - person:
        given_name: Wesley
        family_name: Moore
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Investigation]
    - person:
        given_name: Jie
        family_name: Ren
        orcid: https://orcid.org/0000-0001-5541-433X
        affiliation:
          name: William & Mary
          ror_id: https://ror.org/03hsf0573
        role: [Researcher, Supervision]
    - person:
        given_name: Malachi
        family_name: Schram
        orcid: https://orcid.org/0000-0002-3475-2871
        affiliation:
          name: Thomas Jefferson National Accelerator Facility
          ror_id: https://ror.org/02vwzrd76
        role: [Researcher, Supervision]
    - person:
        given_name: Evgenia
        family_name: Smirni
        orcid: https://orcid.org/0000-0001-8754-581X
        affiliation:
          name: William & Mary
          ror_id: https://ror.org/03hsf0573
        role: [Supervision]
  sponsor_organizations:
    - name: Office of Nuclear Physics
      ror_id: https://ror.org/02atag894
      award_number: DE-AC05-06OR23177
      funding_source: DOE_Program_SC
      program: Nuclear Physics
    - name: Thomas Jefferson National Accelerator Facility
      ror_id: https://ror.org/02vwzrd76
      funding_source: LDRD
      program: Laboratory Directed Research and Development
  sponsoring_doe_program_office: Office of Science
  sponsoring_doe_subprogram: Nuclear Physics
  research_organizations:
    - name: Thomas Jefferson National Accelerator Facility
      ror_id: https://ror.org/02vwzrd76
    - name: William & Mary
      ror_id: https://ror.org/03hsf0573
  facilities:
    - name: Jefferson Lab Computing Cluster
      ror_id: https://ror.org/02vwzrd76
      location:
        description: Thomas Jefferson National Accelerator Facility, Newport News, Virginia, USA
        ror_id: https://ror.org/02vwzrd76
  sensitivity:
    overall_sensitivity: Public
    source_marking_string: not_applicable
    source_marking_scheme: "None"
    classified_status: "No"
    cui_status: "No"
    ucni_status: "No"
  workflow:
    state: Published
    is_intermediate: "No"
accessibility:
  access_policy:
    access_level: Open
  access:
    current_location: https://zenodo.org/records/10058230
    publicly_facing_landing_page_url: https://doi.org/10.5281/zenodo.10058230
    intended_repositories:
      - name: Zenodo
        access_level: Open
        is_primary: "Yes"
        date_deposited: "2023-10-31"
  dataset_scale:
    record_count: 216
    record_unit: files
    compressed_bytes: 23279759360
    uncompressed_bytes: 181000000000
interoperability:
  data_structure:
    formats:
      - CSV (gzip-compressed)
      - TAR
    modalities:
      - time-series
      - tabular
    features:
      - name: "(unlabeled index column)"
        description: "Unlabeled first column (a row index written by pandas); the header cell is empty. Not meaningful across files."
        data_type: int
      - name: "__name__"
        description: "Prometheus metric name; constant within a file (e.g. node_cpu_seconds_total, node_memory_Active_bytes, slurm_node_cpu_alloc)."
        data_type: string
      - name: "cpu"
        description: "CPU index on the node (cpu_data only). Values 0 to 255 in the first CPU file; nodes have different CPU counts."
        data_type: int
        range: "0-255"
      - name: "instance"
        description: "Prometheus scrape target as host:port. In node, disk and memory files it is the compute node, e.g. farm140105:9100 (node_exporter port 9100); its first six characters give the hardware configuration (farm14, farm16, farm18, farm19 or farm23). In slurm files it is the monitoring service host (enpslurm21:9341)."
        data_type: string
      - name: "job"
        description: "Prometheus job label: \"node\" in cpu, disk and memory files, \"slurm\" in slurm files."
        data_type: string
      - name: "mode"
        description: "CPU time mode (cpu_data only): idle, iowait, irq, nice, softirq, steal, system, user. The technical report also lists guest, which does not occur in the first CPU file."
        data_type: string
      - name: "device"
        description: "Block device name (disk_data only), e.g. md126, md126p1 to md126p5, md127, sda, sdb, sdc, sr0 (11 devices in the first disk file)."
        data_type: string
      - name: "node"
        description: "Compute node name without port (slurm_data only), e.g. farm140105."
        data_type: string
      - name: "status"
        description: "Slurm node state the value applies to (slurm_data only). Observed: allocated, completing, down, drained, draining, idle, maint, mixed, reserved, and the same with a trailing * for allocated, completing, down, drained, draining, idle and mixed (node not responding). The report lists further suffixes and states that did not occur in the sample files."
        data_type: string
      - name: "timestamp"
        description: "Time Prometheus collected the sample, as text YYYY-MM-DD HH:MM:SS.fffffffff with nanosecond digits. The time zone is not stated in the files. Samples in the provided files run from 2023-05-19 04:00:00 to 2023-05-23 18:59:59."
        data_type: datetime
        unit: "timestamp string"
        range: "2023-05-19 04:00:00 to 2023-05-23 18:59:59"
      - name: "value"
        description: "Sample value; meaning and unit depend on the metric (see the per-metric entries). Stored as a decimal number."
        data_type: float
      - name: "node_cpu_seconds_total"
        description: "Cumulative seconds each CPU has spent in the given mode, as a counter since boot or the start of the year (per the technical report). Not a rate."
        data_type: float
        unit: "seconds"
        range: "0.0-223534.43 (first CPU file, 2023-05-19 04:00-05:00)"
      - name: "node_disk_io_now"
        description: "(field 9) The only field that should go to zero. Incremented as requests are given to appropriate struct request queue and decremented as they finish."
        data_type: float
        unit: "requests"
        range: "0-279 (first disk file, 2023-05-19 04:00 to 2023-05-20 04:00)"
      - name: "node_disk_io_time_seconds_total"
        description: "(field 10) Number of seconds spent doing I/Os. This field increases so long as field 9 is nonzero."
        data_type: float
        unit: "seconds"
      - name: "node_disk_io_time_weighted_seconds_total"
        description: "(field 11) Weighted # of seconds spent doing I/Os. This field is incremented at each I/O start, I/O completion, I/O merge, or read of these stats by the number of I/Os in progress (field 9) times the number of seconds spent doing I/O since the last update of this field. This can provide an easy measure of both I/O completion time and the backlog that may be accumulating."
        data_type: float
        unit: "seconds"
      - name: "node_disk_read_bytes_total"
        description: "(field 3) This is the total number of bytes read successfully."
        data_type: float
        unit: "bytes"
      - name: "node_disk_reads_completed_total"
        description: "(field 1) This is the total number of reads completed successfully."
        data_type: float
        unit: "reads"
      - name: "node_disk_reads_merged_total"
        description: "(field 2) # of merged. Reads which are adjacent to each other may be merged for efficiency. Thus two 4K reads may become one 8K read before it is ultimately handed to the disk, and so it will be counted (and queued) as only one I/O. This field lets you know how often this was done."
        data_type: float
        unit: "reads"
      - name: "node_disk_read_time_seconds_total"
        description: "(field 4) This is the total number of seconds spent by all reads (as measured from make request() to end that request last())."
        data_type: float
        unit: "seconds"
      - name: "node_disk_writes_completed_total"
        description: "(field 5) This is the total number of writes completed successfully."
        data_type: float
        unit: "writes"
      - name: "node_disk_writes_merged_total"
        description: "(field 6) # of merged. Writes which are adjacent to each other may be merged for efficiency. This field lets you know how often this was done."
        data_type: float
        unit: "writes"
      - name: "node_disk_write_time_seconds_total"
        description: "(field 8) This is the total number of seconds spent by all writes (as measured from make request() to end that request last())."
        data_type: float
        unit: "seconds"
      - name: "node_disk_written_bytes_total"
        description: "(field 7) This is the total number of bytes written successfully."
        data_type: float
        unit: "bytes"
      - name: "node_memory_Active_anon_bytes"
        description: "Subset of Active which is \"anonymous,\" i.e. not backed by a filesystem."
        data_type: float
        unit: "bytes"
        range: "33382400-215748780032"
      - name: "node_memory_Active_bytes"
        description: "Memory that has been used more recently and usually not reclaimed unless absolutely necessary."
        data_type: float
        unit: "bytes"
        range: "164605952-240921858048"
      - name: "node_memory_Active_file_bytes"
        description: "Subset of Active which is backed by a filesystem."
        data_type: float
        unit: "bytes"
        range: "0-167227469824"
      - name: "node_memory_AnonHugePages_bytes"
        description: "Non-file backed huge pages mapped into user-space page tables."
        data_type: float
        unit: "pages"
        range: "0-139752112128"
      - name: "node_memory_AnonPages_bytes"
        description: "Non-file backed pages mapped into user-space pagetables."
        data_type: float
        unit: "bytes"
        range: "115068928-215951712256"
      - name: "node_memory_Bounce_bytes"
        description: "Memory used for block device bounce buffers (Linux /proc/meminfo field Bounce). Not described in the technical report."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "node_memory_Buffers_bytes"
        description: "Relatively temporary storage for raw disk blocks that shouldn't get tremendously large (20 MB or so)."
        data_type: float
        unit: "bytes"
        range: "16384-7870590976"
      - name: "node_memory_Cached_bytes"
        description: "In-memory cache for files read from the disk (the page cache). Doesn't include SwapCached."
        data_type: float
        unit: "bytes"
        range: "14417920-349757878272"
      - name: "node_memory_CmaFree_bytes"
        description: "Free CMA (Contiguous Memory Allocator) pages (bytes)."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "node_memory_CmaTotal_bytes"
        description: "Total CMA (Contiguous Memory Allocator) pages (bytes)."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "node_memory_CommitLimit_bytes"
        description: "This is the total amount of memory currently available to be allocated on the system."
        data_type: float
        unit: "bytes"
        range: "33903833088-287572795392"
      - name: "node_memory_Committed_AS_bytes"
        description: "The amount of memory presently allocated on the system. The committed memory is a sum of all of the memory which has been allocated by processes, even if it has not been \"used\" by them as of yet."
        data_type: float
        unit: "bytes"
        range: "875986944-1558038396928"
      - name: "node_memory_DirectMap1G_bytes"
        description: "Breakdown of page table sizes (1G) used in the kernel's identity mapping of RAM."
        data_type: float
        unit: "bytes"
        range: "6442450944-539018395648"
      - name: "node_memory_DirectMap2M_bytes"
        description: "Breakdown of page table sizes (2M) used in the kernel's identity mapping of RAM."
        data_type: float
        unit: "bytes"
        range: "3917479936-63235424256"
      - name: "node_memory_DirectMap4k_bytes"
        description: "Breakdown of page table sizes (4k) used in the kernel's identity mapping of RAM."
        data_type: float
        unit: "bytes"
        range: "189988864-1130635264"
      - name: "node_memory_Dirty_bytes"
        description: "Memory which is waiting to get written back to the disk."
        data_type: float
        unit: "bytes"
        range: "0-92217004032"
      - name: "node_memory_HardwareCorrupted_bytes"
        description: "The amount of RAM/memory in KB, the kernel identifies as corrupted. (Listed in the technical report; its file was not among the provided examples.)"
        data_type: float
        unit: "bytes"
      - name: "node_memory_HugePages_Free"
        description: "The number of huge pages in the pool that are not yet allocated."
        data_type: float
        unit: "pages"
        range: "0-0"
      - name: "node_memory_HugePages_Rsvd"
        description: "Short for \"reserved,\" this is the number of huge pages for which a commitment to allocate from the pool has been made, but no allocation has yet been made. Reserved huge pages guarantee that an application will be able to allocate a huge page from the pool of huge pages at fault time."
        data_type: float
        unit: "pages"
        range: "0-0"
      - name: "node_memory_HugePages_Surp"
        description: "Short for \"surplus,\" this is the number of huge pages in the pool above the value in /proc/sys/vm/nr hugepages."
        data_type: float
        unit: "pages"
        range: "0-0"
      - name: "node_memory_HugePages_Total"
        description: "The size of the pool of huge pages."
        data_type: float
        unit: "pages"
        range: "0-0"
      - name: "node_memory_Hugepagesize_bytes"
        description: "The default hugepage size."
        data_type: float
        unit: "bytes"
        range: "2097152-2097152"
      - name: "node_memory_Inactive_anon_bytes"
        description: "Subset of Inactive which is \"anonymous,\" i.e. not backed by a filesystem."
        data_type: float
        unit: "bytes"
        range: "11866112-34223841280"
      - name: "node_memory_Inactive_bytes"
        description: "Memory which has been less recently used. It is more eligible to be reclaimed for other purposes."
        data_type: float
        unit: "bytes"
        range: "282279936-335833296896"
      - name: "node_memory_Inactive_file_bytes"
        description: "Subset of Inactive which is backed by a filesystem."
        data_type: float
        unit: "bytes"
        range: "0-333977247744"
      - name: "node_memory_KernelStack_bytes"
        description: "Memory consumed by the kernel stacks of all tasks."
        data_type: float
        unit: "bytes"
        range: "12091392-389726208"
      - name: "node_memory_Mapped_bytes"
        description: "Files which have been mapped, such as libraries."
        data_type: float
        unit: "bytes"
        range: "2486272-109086887936"
      - name: "node_memory_MemAvailable_bytes"
        description: "An estimate of how much memory is avail- able for starting new applications, without swapping. Calculated from MemFree, SRe- claimable, the size of the file LRU lists, and the low watermarks in each zone. The estimate takes into account that the system needs some page cache to function well, and that not all reclaimable slab will be reclaimable, due to items being in use. The impact of those factors will vary from system to system."
        data_type: float
        unit: "bytes"
        range: "52547584-531014668288"
      - name: "node_memory_MemFree_bytes"
        description: "Total free RAM. On highmem systems, the sum of LowFree+HighFree."
        data_type: float
        unit: "bytes"
        range: "166535168-530682867712"
      - name: "node_memory_MemTotal_bytes"
        description: "Total usable RAM (i.e. physical RAM minus a few reserved bits and the kernel binary code)."
        data_type: float
        unit: "bytes"
        range: "33447940096-540785864704"
      - name: "node_memory_Mlocked_bytes"
        description: "Memory locked with mlock()."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "node_memory_NFS_Unstable_bytes"
        description: "Pages which have been written to an NFS or Lustre server, but have not been committed to stable storage."
        data_type: float
        unit: "bytes"
        range: "0-3409534976"
      - name: "node_memory_PageTables_bytes"
        description: "Memory consumed by userspace page tables."
        data_type: float
        unit: "bytes"
        range: "1495040-761303040"
      - name: "node_memory_Percpu_bytes"
        description: "Memory allocated to the percpu allocator used to back percpu allocations. This stat excludes the cost of metadata."
        data_type: float
        unit: "bytes"
        range: "11010048-113246208"
      - name: "node_memory_Shmem_bytes"
        description: "Total memory used by shared memory (shmem) and tmpfs."
        data_type: float
        unit: "bytes"
        range: "815104-496893952"
      - name: "node_memory_Slab_bytes"
        description: "In-kernel data structures cache"
        data_type: float
        unit: "bytes"
        range: "174931968-39954198528"
      - name: "node_memory_SReclaimable_bytes"
        description: "Part of Slab, that might be reclaimed, such as caches."
        data_type: float
        unit: "bytes"
        range: "63774720-22319345664"
      - name: "node_memory_SUnreclaim_bytes"
        description: "Part of Slab, that cannot be reclaimed on memory pressure."
        data_type: float
        unit: "bytes"
        range: "111157248-25059307520"
      - name: "node_memory_SwapCached_bytes"
        description: "Memory that once was swapped out, is swapped back in but still also is in the swapfile (if memory is needed it doesn't need to be swapped out AGAIN because it is already in the swapfile. This saves I/O)."
        data_type: float
        unit: "bytes"
        range: "0-3522838528"
      - name: "node_memory_SwapFree_bytes"
        description: "Memory which has been evicted from RAM, and is temporarily on the disk."
        data_type: float
        unit: "bytes"
        range: "0-17179865088"
      - name: "node_memory_SwapTotal_bytes"
        description: "Total amount of swap space available."
        data_type: float
        unit: "bytes"
        range: "0-17179865088"
      - name: "node_memory_Unevictable_bytes"
        description: "Memory allocated for userspace which cannot be reclaimed, such as mlocked pages, ramfs backing pages, secret memfd pages etc."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "node_memory_VmallocChunk_bytes"
        description: "Largest contiguous block of vmalloc areas which is free."
        data_type: float
        unit: "bytes"
        range: "34907931922432-35166655344640"
      - name: "node_memory_VmallocTotal_bytes"
        description: "Total size of vmalloc virtual address space."
        data_type: float
        unit: "bytes"
        range: "35184372087808-35184372087808"
      - name: "node_memory_VmallocUsed_bytes"
        description: "Amount of vmalloc area which is used."
        data_type: float
        unit: "bytes"
        range: "378445824-1584259072"
      - name: "node_memory_Writeback_bytes"
        description: "Memory which is actively being written back to the disk. 6 name instance job timestamp value 11 node memory Active bytes farm140105:9100 node 2023-05-19 04:00:52.737999872 11222962176.0 12 node memory Active bytes farm140108:9100 node 2023-05-19 04:00:50.910000128 19978526720.0 13 node memory Active bytes farm140109:9100 node 2023-05-19 04:00:52.364999936 19792236544."
        data_type: float
        unit: "bytes"
        range: "0-1479639040"
      - name: "node_memory_WritebackTmp_bytes"
        description: "Memory used by FUSE for temporary write- back buffers."
        data_type: float
        unit: "bytes"
        range: "0-0"
      - name: "slurm_node_cpu_alloc"
        description: "Allocated CPUs: CPUs allocated to a job, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart."
        data_type: float
        unit: "CPUs"
        range: "0-256"
      - name: "slurm_node_cpu_idle"
        description: "Idle CPUs: CPUs not allocated to a job and available for use, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart."
        data_type: float
        unit: "CPUs"
        range: "0-256"
      - name: "slurm_node_cpu_other"
        description: "Other CPUs: CPUs currently unavailable for use, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart."
        data_type: float
        unit: "CPUs"
        range: "0-256"
      - name: "slurm_node_cpu_total"
        description: "Total CPUs on the node, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart."
        data_type: float
        unit: "CPUs"
        range: "48-256"
    language: "en"
    temporal_coverage:
      start_date: "2023-05-19"
      end_date: "2023-05-23"
      description: "Samples run from 2023-05-19 04:00 to 2023-05-23 19:00 (time zone not stated in the files). May 19-22 normal behavior; May 23 includes an anomalous event."
  provenance:
    was_generated_by: "Metrics were scraped by a Prometheus server from node_exporter and a Slurm exporter running on the Jefferson Lab Computing Cluster, which runs physics analysis and simulation jobs, and were then exported to CSV."
    processing_steps: "Per the technical report, data were retrieved from Prometheus through its query API (the report gives a rate() query over a 144-second lookback as an example). The CPU files hold cumulative counters, not rates. Files were exported as CSV and gzip-compressed, and CPU files are sharded by time. No labels were added."
    software_environment:
      hpc_environment: Jefferson Lab Computing Cluster scheduled with Slurm
  dates:
    data_collection_start: "2023-05-19"
    data_collection_end: "2023-05-23"
    issued: "2023-10-31"
  semantic_layer:
    semantic_context:
      - Prometheus and node_exporter metric naming conventions
  related_resources:
    software:
      - name: Prometheus
        identifier:
          type: url
          value: https://prometheus.io/
        relationship: collects
      - name: Node Exporter
        identifier:
          type: url
          value: https://github.com/prometheus/node_exporter
        relationship: generates
      - name: CGroupV2 Exporter
        identifier:
          type: other
          value: "JLab-developed Golang exporter, no public repository; described in the supplementary note of 10.1109/MS.2024.3424256"
        relationship: other
      - name: Consul
        identifier:
          type: url
          value: https://www.consul.io/
        relationship: other
      - name: Puppet
        identifier:
          type: url
          value: https://www.puppet.com/
        relationship: other
    publications:
      - value: "10.48550/arXiv.2311.16129"
        type: doi
        relationship: is_documented_by
      - value: "10.1109/MS.2024.3424256"
        type: doi
        relationship: is_cited_by
      - value: "10.1145/3797905.3800527"
        type: doi
        relationship: is_cited_by
      - value: "10.1007/978-3-032-24923-4_8"
        type: doi
        relationship: is_cited_by
      - value: "10.1051/epjconf/202533701120"
        type: doi
        relationship: is_cited_by
reusability:
  license:
    spdx_id: CC-BY-4.0
    name: Creative Commons Attribution 4.0 International
    url: https://creativecommons.org/licenses/by/4.0/
  stewardship:
    level: Repository_Managed
    maintainer:
      organization:
        name: Zenodo
        role: [Distributor, Publisher]
    update_frequency: "None"
    versioning_strategy: "The data will not change. A new version may be issued to add this data card; the DOI 10.5281/zenodo.10058229 always resolves to the latest version."
  data_quality:
    completeness: "Samples can be missing when hosts or exporters were down or unable to respond promptly. Slurm metrics were targeted every 30 seconds and other metrics once a minute; in the Slurm files examined, samples for a node are mostly 60 seconds apart (6,595 of 6,723 gaps for one node), with 30-second gaps in 128 cases."
    known_issues: "Unlabeled: the exact start time of the May 23 anomaly and the affected nodes are unknown, and the cause is not documented. CPU and disk values are cumulative counters, so users must compute differences or rates themselves. The unlabeled first column of every CSV is a pandas row index, not data. Several memory metrics (Bounce, CmaFree, CmaTotal, HugePages_*) are constant zero in the files examined."
    validation_methods: "Technical review by Malachi Schram and Bryan Hess on 2023-10-01; no formal release review has been completed."
  citation:
    preferred_citation:
      author: "McSpadden, Diana; Alanazi, Yasir; Hess, Bryan; Hild, Laura; Jones, Mark; Lu, Yiyang; Mohammed, Ahmed; Moore, Wesley; Ren, Jie; Schram, Malachi; Smirni, Evgenia"
      title: "Dataset for Investigating Anomalies in Compute Clusters"
      year: "2023"
      publisher: Zenodo
      doi: "10.5281/zenodo.10058230"
      url: https://doi.org/10.5281/zenodo.10058230
  integrity:
    checksum_available: "Yes"
    checksum_type: md5
    checksum_value: ec9faef349a62c565c45fcbe8a1e9a6d
    fixity_policy: "Checksum covers the whole tar archive (acc_202305_19to23.tar), as reported by Zenodo."
governed_use:
  use_governance:
    current_use: "Cited by three papers on continual learning and MLOps for clusters, HPC telemetry prediction, and job-state and CPU-power prediction."
    intended_use: "Research on anomaly detection and digital twins of compute clusters."
    permitted_use: "Reuse under CC-BY-4.0 with attribution"
    out_of_scope_use: "Drawing conclusions about other hardware configurations or other clusters; the data is valid only for the hardware configurations it represents."
  non_sensitivity_governance_metadata:
    export_control:
      export_control_status: Unknown
      foreign_national_access_status: Unknown
    privacy:
      privacy_status: "No"
      pii_status: "No"
      phi_status: "No"
    rights_release_records:
      ip_restriction_type: "None"
      agreement_required: "No"
      public_release_status: Pending
      record_status: Contractor_Record
  compliance:
    doe_data_management_plan: Unknown
    osti_elink2_metadata_compliant: Unknown
    irb_approved: not_applicable
  review_provenance_companion:
    - source_review_reference: "Technical review; no review document on file"
      review_purpose: "Technical review before release on Zenodo"
      review_date: "2023-10-01"
      comments: "Technical review only. No official institutional release review has been completed."
      reviewed_by:
        person:
          given_name: Malachi
          family_name: Schram
          orcid: https://orcid.org/0000-0002-3475-2871
          affiliation:
            name: Thomas Jefferson National Accelerator Facility
            ror_id: https://ror.org/02vwzrd76
    - source_review_reference: "Technical review; no review document on file"
      review_purpose: "Technical review before release on Zenodo"
      review_date: "2023-10-01"
      comments: "Technical review only. No official institutional release review has been completed."
      reviewed_by:
        person:
          given_name: Bryan
          family_name: Hess
          orcid: https://orcid.org/0000-0003-3391-7045
          affiliation:
            name: Thomas Jefferson National Accelerator Facility
            ror_id: https://ror.org/02vwzrd76
ai_usability:
  ai_usage:
    training_use_status: "Yes"
    inference_use_status: "Yes"
    evaluation_use_status: "Yes"
    restrictions: "Attribution under CC-BY-4.0. Valid only for the hardware configurations represented in the data."
    bias_risks: "Single cluster (Jefferson Lab Computing Cluster, farm nodes), five days, five hardware configurations (farm14, farm16, farm18, farm19, farm23); models may not transfer to other hardware or workloads."
    safety_considerations: "None"
    human_review_required: "No"
---

# Datacard for Dataset for Investigating Anomalies in Compute Clusters

**Last Updated**: 2026-12-01

> Initial author of this card: Claude Code v2.1.322 (Sonnet 5.5). Human reviewer and contact: Diana McSpadden.

### Machine Usability Snapshot

| Intended Capability | DataCard Support |
| ------ | ------ |
| Discoverability | Yes |
| Accessibility | Yes |
| Interoperability | Yes |
| Reusability | Yes |
| Governed Use | Yes |
| AI Usability | Yes |
| License Clarity | Yes |
| Checksum / Fixity | Yes |
| Semantic Context | Yes (naming conventions only) |

# ---- Discoverable ----

## Description

### Dataset Description

Prometheus time-series metrics from 332 compute nodes of the Jefferson Lab Computing Cluster, collected May 19-23, 2023 (samples run from 2023-05-19 04:00 to 2023-05-23 19:00; the time zone is not stated in the files). May 19-22 reflects normal behavior and May 23 includes an anomalous event severe enough that JLab IT Operations staff had to intervene. The dataset has eight CPU, 11 disk, 47 memory and 22 Slurm metrics across five hardware configurations, over one million records and more than 180 GB of raw data.

### Domain and Purpose

Mathematics and Computing. The data was collected to support a digital twin of a compute cluster and research on detecting anomalous events in batch clusters. The cluster runs physics analysis jobs on data from the laboratory's electron accelerator and simulation jobs that generate large amounts of flat data.

## Keywords

HPC, machine learning, anomaly, digital twin, compute cluster, CPU, disk, memory, slurm

## Sensitivity

### Security / Marking Considerations

Public, with no marking. Not classified, CUI or UCNI. The files contain no user names or job names. They do contain compute-node hostnames (the `instance` column, e.g. `farm140105:9100`, and the Slurm `node` column) and the hostname of the Slurm monitoring service (`enpslurm21:9341`). The first six characters of a node name encode the hardware configuration.

## Context and Provenance

### Resources used, including funding and facilities, to create the dataset

Funded under DOE contract DE-AC05-06OR23177 (DOE Office of Science, Office of Nuclear Physics). The research was conducted under the Laboratory Directed Research and Development (LDRD) program at Thomas Jefferson National Accelerator Facility for the U.S. Department of Energy. Data was collected on the Jefferson Lab Computing Cluster at the Thomas Jefferson National Accelerator Facility.

### Developed by

Diana McSpadden, Yasir Alanazi, Bryan Hess, Laura Hild, Mark Jones, Yiyang Lu, Ahmed Mohammed, Wesley Moore, Jie Ren, Malachi Schram and Evgenia Smirni, at JLab and William & Mary. Roles are recorded per author in the metadata.

### Contributed by

No separate contributors beyond the authors.

## Methods

### Dataset generation, collection, and procedures

The anomaly investigated in this dataset occurred on May 23, 2023 and was data collection was opportunistic in nature, meaning it was not planned or triggered intentionally.

A Prometheus server scraped Node Exporter and a Slurm exporter on the cluster; Consul handled service discovery and Puppet deployed the exporters. Slurm metrics were targeted every 30 seconds and all other metrics once a minute, and some samples are missing when hosts or exporters were down or slow to respond.

---

# ---- Accessible ----

## Sharing & Access

Open access on Zenodo: https://doi.org/10.5281/zenodo.10058230. No account or agreement is needed. Contact: Diana McSpadden, dianam@jlab.org.

---

# ---- Interoperable ----

## Data Structure

### Files & Structure

One tar archive, `acc_202305_19to23.tar` (23,279,759,360 bytes), with four directories of gzip-compressed CSV files:

| Directory | Files | Columns |
|---|---|---|
| `cpu_data` | 115 | `__name__, cpu, instance, job, mode, timestamp, value` |
| `disk_data` | 44 | `__name__, device, instance, job, timestamp, value` |
| `memory_data` | 53 | `__name__, instance, job, timestamp, value` |
| `slurm_data` | 4 | `__name__, instance, job, node, status, timestamp, value` |

Every CSV also begins with an unlabeled index column (a pandas row index, not data).

CPU files are named `node_cpu_seconds_total_<n>.csv.gz`, where `<n>` is a time shard. The Slurm files are `slurm_node_cpu_alloc`, `slurm_node_cpu_idle`, `slurm_node_cpu_other` and `slurm_node_cpu_total` (`.csv.gz`), and their `status` column holds the Slurm node states described below.

### Specialized formats or other abbreviations used

The hardware configuration is the first six characters of `instance` or `node`: `farm14`, `farm16`, `farm18`, `farm19` or `farm23`. The configurations differ mainly in CPUs per node; their CPU counts and models are not documented here. Slurm `status` values observed in all four Slurm files are allocated, completing, down, drained, draining, idle, maint, mixed and reserved, plus the same names with a trailing `*` for allocated, completing, down, drained, draining, idle and mixed (the node is not responding). The technical report defines further suffixes and states. All four Slurm files have the same 16 status values and the same 329 nodes. In `cpu_data`, the `mode` column holds the eight CPU time modes idle, iowait, irq, nice, softirq, steal, system and user.

## Related Resources

### Related datasets, standards, metadata, and ontologies

None.

### Related publications

- Technical report (documents the dataset): https://doi.org/10.48550/arXiv.2311.16129
- Cited by: *Establishing Machine Learning Operations for Continual Learning in Computing Clusters*, IEEE Software 42(1), 2025: https://doi.org/10.1109/MS.2024.3424256
- Cited by: *Mantis: Decoding HPC Telemetry Data for Robust System Prediction*, ACM ICS 2026: https://doi.org/10.1145/3797905.3800527
- Cited by: *Machine Learning for Predicting Job States and CPU Power on a Supercomputer*, CCIS, 2026: https://doi.org/10.1007/978-3-032-24923-4_8

### Related software

- Prometheus (https://prometheus.io/): scraped and stored the metrics.
- Node Exporter (https://github.com/prometheus/node_exporter): exported the node CPU, disk and memory metrics.
- CGroupV2 Exporter: JLab-developed Golang exporter for per-job Slurm cgroup statistics; part of the same monitoring stack. It has no public repository.
- Consul (https://www.consul.io/): service discovery that let Prometheus find the exporters.
- Puppet (https://www.puppet.com/): deployed Consul and Node Exporter. The stack is described in the supplementary note to https://doi.org/10.1109/MS.2024.3424256.

### Related ai model

None.

## Understanding the Data

### List of variable name(s), description(s), unit(s), and value labels for each variable in the dataset/file.

Every CSV has the columns below (a given file uses only the subset listed for its directory). Timestamps are text with nanosecond digits; the files do not state the time zone. Observed ranges come from the example files examined when this card was drafted: the first CPU file (2023-05-19 04:00-05:00), the first disk file (2023-05-19 04:00 to 2023-05-20 04:00), and whole-period memory and Slurm files. Ranges marked "not measured" were not available.

#### Columns

| Column | Type | Present in | Description |
|---|---|---|---|
| `(unlabeled index column)` | int | all | Unlabeled first column (a row index written by pandas); the header cell is empty. Not meaningful across files. |
| `__name__` | string | all | Prometheus metric name; constant within a file (e.g. node_cpu_seconds_total, node_memory_Active_bytes, slurm_node_cpu_alloc). |
| `cpu` | int | cpu_data | CPU index on the node (cpu_data only). Values 0 to 255 in the first CPU file; nodes have different CPU counts. |
| `instance` | string | all | Prometheus scrape target as host:port. In node, disk and memory files it is the compute node, e.g. farm140105:9100 (node_exporter port 9100); its first six characters give the hardware configuration (farm14, farm16, farm18, farm19 or farm23). In slurm files it is the monitoring service host (enpslurm21:9341). |
| `job` | string | all | Prometheus job label: "node" in cpu, disk and memory files, "slurm" in slurm files. |
| `mode` | string | cpu_data | CPU time mode (cpu_data only): idle, iowait, irq, nice, softirq, steal, system, user. The technical report also lists guest, which does not occur in the first CPU file. |
| `device` | string | disk_data | Block device name (disk_data only), e.g. md126, md126p1 to md126p5, md127, sda, sdb, sdc, sr0 (11 devices in the first disk file). |
| `node` | string | slurm_data | Compute node name without port (slurm_data only), e.g. farm140105. |
| `status` | string | slurm_data | Slurm node state the value applies to (slurm_data only). Observed: allocated, completing, down, drained, draining, idle, maint, mixed, reserved, and the same with a trailing * for allocated, completing, down, drained, draining, idle and mixed (node not responding). The report lists further suffixes and states that did not occur in the sample files. |
| `timestamp` | datetime | all | Time Prometheus collected the sample, as text YYYY-MM-DD HH:MM:SS.fffffffff with nanosecond digits. The time zone is not stated in the files. Samples in the provided files run from 2023-05-19 04:00:00 to 2023-05-23 18:59:59. |
| `value` | float | all | Sample value; meaning and unit depend on the metric (see the per-metric entries). Stored as a decimal number. |

#### CPU metric (`cpu_data`)

| Metric | Unit | Observed range | Description |
|---|---|---|---|
| `node_cpu_seconds_total` | seconds | 0.0-223534.43 (first CPU file, 2023-05-19 04:00-05:00) | Cumulative seconds each CPU has spent in the given mode, as a counter since boot or the start of the year (per the technical report). Not a rate. |

Mode values: idle, iowait, irq, nice, softirq, steal, system, user (the technical report also lists guest, which did not occur in the file examined).

#### Disk metrics (`disk_data`)

| Metric | Unit | Observed range | Description |
|---|---|---|---|
| `node_disk_io_now` | requests | 0-279 (first disk file, 2023-05-19 04:00 to 2023-05-20 04:00) | (field 9) The only field that should go to zero. Incremented as requests are given to appropriate struct request queue and decremented as they finish. |
| `node_disk_io_time_seconds_total` | seconds | not measured | (field 10) Number of seconds spent doing I/Os. This field increases so long as field 9 is nonzero. |
| `node_disk_io_time_weighted_seconds_total` | seconds | not measured | (field 11) Weighted # of seconds spent doing I/Os. This field is incremented at each I/O start, I/O completion, I/O merge, or read of these stats by the number of I/Os in progress (field 9) times the number of seconds spent doing I/O since the last update of this field. This can provide an easy measure of both I/O completion time and the backlog that may be accumulating. |
| `node_disk_read_bytes_total` | bytes | not measured | (field 3) This is the total number of bytes read successfully. |
| `node_disk_reads_completed_total` | reads | not measured | (field 1) This is the total number of reads completed successfully. |
| `node_disk_reads_merged_total` | reads | not measured | (field 2) # of merged. Reads which are adjacent to each other may be merged for efficiency. Thus two 4K reads may become one 8K read before it is ultimately handed to the disk, and so it will be counted (and queued) as only one I/O. This field lets you know how often this was done. |
| `node_disk_read_time_seconds_total` | seconds | not measured | (field 4) This is the total number of seconds spent by all reads (as measured from make request() to end that request last()). |
| `node_disk_writes_completed_total` | writes | not measured | (field 5) This is the total number of writes completed successfully. |
| `node_disk_writes_merged_total` | writes | not measured | (field 6) # of merged. Writes which are adjacent to each other may be merged for efficiency. This field lets you know how often this was done. |
| `node_disk_write_time_seconds_total` | seconds | not measured | (field 8) This is the total number of seconds spent by all writes (as measured from make request() to end that request last()). |
| `node_disk_written_bytes_total` | bytes | not measured | (field 7) This is the total number of bytes written successfully. |

#### Memory metrics (`memory_data`)

| Metric | Unit | Observed range | Description |
|---|---|---|---|
| `node_memory_Active_anon_bytes` | bytes | 33382400-215748780032 | Subset of Active which is "anonymous," i.e. not backed by a filesystem. |
| `node_memory_Active_bytes` | bytes | 164605952-240921858048 | Memory that has been used more recently and usually not reclaimed unless absolutely necessary. |
| `node_memory_Active_file_bytes` | bytes | 0-167227469824 | Subset of Active which is backed by a filesystem. |
| `node_memory_AnonHugePages_bytes` | pages | 0-139752112128 | Non-file backed huge pages mapped into user-space page tables. |
| `node_memory_AnonPages_bytes` | bytes | 115068928-215951712256 | Non-file backed pages mapped into user-space pagetables. |
| `node_memory_Bounce_bytes` | bytes | 0-0 | Memory used for block device bounce buffers (Linux /proc/meminfo field Bounce). Not described in the technical report. |
| `node_memory_Buffers_bytes` | bytes | 16384-7870590976 | Relatively temporary storage for raw disk blocks that shouldn't get tremendously large (20 MB or so). |
| `node_memory_Cached_bytes` | bytes | 14417920-349757878272 | In-memory cache for files read from the disk (the page cache). Doesn't include SwapCached. |
| `node_memory_CmaFree_bytes` | bytes | 0-0 | Free CMA (Contiguous Memory Allocator) pages (bytes). |
| `node_memory_CmaTotal_bytes` | bytes | 0-0 | Total CMA (Contiguous Memory Allocator) pages (bytes). |
| `node_memory_CommitLimit_bytes` | bytes | 33903833088-287572795392 | This is the total amount of memory currently available to be allocated on the system. |
| `node_memory_Committed_AS_bytes` | bytes | 875986944-1558038396928 | The amount of memory presently allocated on the system. The committed memory is a sum of all of the memory which has been allocated by processes, even if it has not been "used" by them as of yet. |
| `node_memory_DirectMap1G_bytes` | bytes | 6442450944-539018395648 | Breakdown of page table sizes (1G) used in the kernel's identity mapping of RAM. |
| `node_memory_DirectMap2M_bytes` | bytes | 3917479936-63235424256 | Breakdown of page table sizes (2M) used in the kernel's identity mapping of RAM. |
| `node_memory_DirectMap4k_bytes` | bytes | 189988864-1130635264 | Breakdown of page table sizes (4k) used in the kernel's identity mapping of RAM. |
| `node_memory_Dirty_bytes` | bytes | 0-92217004032 | Memory which is waiting to get written back to the disk. |
| `node_memory_HardwareCorrupted_bytes` | bytes | not measured | The amount of RAM/memory in KB, the kernel identifies as corrupted. (Listed in the technical report; its file was not among the provided examples.) |
| `node_memory_HugePages_Free` | pages | 0-0 | The number of huge pages in the pool that are not yet allocated. |
| `node_memory_HugePages_Rsvd` | pages | 0-0 | Short for "reserved," this is the number of huge pages for which a commitment to allocate from the pool has been made, but no allocation has yet been made. Reserved huge pages guarantee that an application will be able to allocate a huge page from the pool of huge pages at fault time. |
| `node_memory_HugePages_Surp` | pages | 0-0 | Short for "surplus," this is the number of huge pages in the pool above the value in /proc/sys/vm/nr hugepages. |
| `node_memory_HugePages_Total` | pages | 0-0 | The size of the pool of huge pages. |
| `node_memory_Hugepagesize_bytes` | bytes | 2097152-2097152 | The default hugepage size. |
| `node_memory_Inactive_anon_bytes` | bytes | 11866112-34223841280 | Subset of Inactive which is "anonymous," i.e. not backed by a filesystem. |
| `node_memory_Inactive_bytes` | bytes | 282279936-335833296896 | Memory which has been less recently used. It is more eligible to be reclaimed for other purposes. |
| `node_memory_Inactive_file_bytes` | bytes | 0-333977247744 | Subset of Inactive which is backed by a filesystem. |
| `node_memory_KernelStack_bytes` | bytes | 12091392-389726208 | Memory consumed by the kernel stacks of all tasks. |
| `node_memory_Mapped_bytes` | bytes | 2486272-109086887936 | Files which have been mapped, such as libraries. |
| `node_memory_MemAvailable_bytes` | bytes | 52547584-531014668288 | An estimate of how much memory is available for starting new applications, without swapping. Calculated from MemFree, SReclaimable, the size of the file LRU lists, and the low watermarks in each zone. The estimate takes into account that the system needs some page cache to function well, and that not all reclaimable slab will be reclaimable, due to items being in use. The impact of those factors will vary from system to system. |
| `node_memory_MemFree_bytes` | bytes | 166535168-530682867712 | Total free RAM. On highmem systems, the sum of LowFree+HighFree. |
| `node_memory_MemTotal_bytes` | bytes | 33447940096-540785864704 | Total usable RAM (i.e. physical RAM minus a few reserved bits and the kernel binary code). |
| `node_memory_Mlocked_bytes` | bytes | 0-0 | Memory locked with mlock(). |
| `node_memory_NFS_Unstable_bytes` | bytes | 0-3409534976 | Pages which have been written to an NFS or Lustre server, but have not been committed to stable storage. |
| `node_memory_PageTables_bytes` | bytes | 1495040-761303040 | Memory consumed by userspace page tables. |
| `node_memory_Percpu_bytes` | bytes | 11010048-113246208 | Memory allocated to the percpu allocator used to back percpu allocations. This stat excludes the cost of metadata. |
| `node_memory_Shmem_bytes` | bytes | 815104-496893952 | Total memory used by shared memory (shmem) and tmpfs. |
| `node_memory_Slab_bytes` | bytes | 174931968-39954198528 | In-kernel data structures cache |
| `node_memory_SReclaimable_bytes` | bytes | 63774720-22319345664 | Part of Slab, that might be reclaimed, such as caches. |
| `node_memory_SUnreclaim_bytes` | bytes | 111157248-25059307520 | Part of Slab, that cannot be reclaimed on memory pressure. |
| `node_memory_SwapCached_bytes` | bytes | 0-3522838528 | Memory that once was swapped out, is swapped back in but still also is in the swapfile (if memory is needed it doesn't need to be swapped out AGAIN because it is already in the swapfile. This saves I/O). |
| `node_memory_SwapFree_bytes` | bytes | 0-17179865088 | Memory which has been evicted from RAM, and is temporarily on the disk. |
| `node_memory_SwapTotal_bytes` | bytes | 0-17179865088 | Total amount of swap space available. |
| `node_memory_Unevictable_bytes` | bytes | 0-0 | Memory allocated for userspace which cannot be reclaimed, such as mlocked pages, ramfs backing pages, secret memfd pages etc. |
| `node_memory_VmallocChunk_bytes` | bytes | 34907931922432-35166655344640 | Largest contiguous block of vmalloc areas which is free. |
| `node_memory_VmallocTotal_bytes` | bytes | 35184372087808-35184372087808 | Total size of vmalloc virtual address space. |
| `node_memory_VmallocUsed_bytes` | bytes | 378445824-1584259072 | Amount of vmalloc area which is used. |
| `node_memory_Writeback_bytes` | bytes | 0-1479639040 | Memory which is actively being written back to the disk. 6 name instance job timestamp value 11 node memory Active bytes farm140105:9100 node 2023-05-19 04:00:52.737999872 11222962176.0 12 node memory Active bytes farm140108:9100 node 2023-05-19 04:00:50.910000128 19978526720.0 13 node memory Active bytes farm140109:9100 node 2023-05-19 04:00:52.364999936 19792236544. |
| `node_memory_WritebackTmp_bytes` | bytes | 0-0 | Memory used by FUSE for temporary writeback buffers. |

The technical report lists 47 memory metrics. Bounce, CmaFree, CmaTotal and the HugePages metrics are constant zero in the files examined. HardwareCorrupted is in the report, but its file was not examined.

#### Slurm metrics (`slurm_data`)

| Metric | Unit | Observed range | Description |
|---|---|---|---|
| `slurm_node_cpu_alloc` | CPUs | 0-256 | Allocated CPUs: CPUs allocated to a job, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart. |
| `slurm_node_cpu_idle` | CPUs | 0-256 | Idle CPUs: CPUs not allocated to a job and available for use, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart. |
| `slurm_node_cpu_other` | CPUs | 0-256 | Other CPUs: CPUs currently unavailable for use, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart. |
| `slurm_node_cpu_total` | CPUs | 48-256 | Total CPUs on the node, per node and Slurm state. Target interval 30 s per the technical report; in the file examined, node samples are mostly 60 s apart. |

Status values are the Slurm node states listed under "Specialized formats" above.

### Codes used for missing data

No missing-data codes; missing samples are simply absent.

### Example of the contents

See the technical report: https://doi.org/10.48550/arXiv.2311.16129

### Data Processing

Per the technical report, data were retrieved from Prometheus through its query API (the report gives a `rate()` query over a 144-second lookback as an example). The CPU files hold cumulative counters, not rates. Files were exported as CSV and gzip-compressed, and CPU files are sharded by time. No labels were added.

### Software used to preprocess/ clean/ label the data

Not recorded in this card.

## Semantic / Schema Information

No formal schema or ontology. Column and metric names follow Prometheus and node_exporter conventions.

---

# ---- Reusable ----

## Citation

```bibtex
@dataset{mcspadden_2023_10058230,
  author    = {McSpadden, Diana and Alanazi, Yasir and Hess, Bryan and Hild, Laura and Jones, Mark and Lu, Yiyang and Mohammed, Ahmed and Moore, Wesley and Ren, Jie and Schram, Malachi and Smirni, Evgenia},
  title     = {Dataset for Investigating Anomalies in Compute Clusters},
  year      = {2023},
  publisher = {Zenodo},
  doi       = {10.5281/zenodo.10058230}
}
```

## License and Usage Rights

CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/). Attribution is required. No agreement is required and there is no IP restriction.

## Maintenance & Updates

Stewarded by Zenodo (repository managed; maintainer role Distributor and Publisher). The data is static. A new version may be issued to add this data card, and the concept DOI 10.5281/zenodo.10058229 always resolves to the latest version.

## Data Characteristics

Long-format time series, one row per metric sample. See the file table above. CPU and disk values are cumulative counters. The first column of each CSV is an unlabeled pandas row index. The per-metric units and value ranges are in the `features` metadata.

## Data Quality & Limitations

- Samples can be missing when hosts or exporters were down or unresponsive.
- Slurm metrics were targeted every 30 seconds and the rest once a minute. In the Slurm files, samples for a node are mostly 60 seconds apart (6,595 of 6,723 gaps for one node), with 30-second gaps in 128 cases.
- CPU and disk values are cumulative counters, so differences or rates must be computed by the user. Several memory metrics are constant zero in the files examined.
- The files contain compute-node hostnames (e.g. `farm140105:9100`) and the Slurm monitoring host (`enpslurm21:9341`), but no user names or job names. The dataset authors confirmed that publishing these hostnames is acceptable.
- The dataset is unlabeled: the start time of the May 23 anomaly and the affected nodes are unknown, and its cause is not documented. Use it for unsupervised methods.
- One cluster, five days, five hardware configurations. The data is valid only for those configurations.

## Integrity & Versioning

Checksum md5 `ec9faef349a62c565c45fcbe8a1e9a6d` for the whole tar archive, as reported by Zenodo. Version 1.0.0; the data will not change.

---

# ---- Governed Use ----

## Access and Permissions

Public and open. Export control status and foreign national access are Unknown, because no formal review has taken place. PII, PHI and privacy: No. No IP restriction and no agreement required. Records are treated as contractor records (DOE contract DE-AC05-06OR23177).

## Access conditions

None. The data can be downloaded from Zenodo without an account.

## Review Provenance

### Release review process

A technical review was done by Malachi Schram and Bryan Hess on 2023-10-01. No official institutional release review has been completed, so `public_release_status` is Pending. The DOE data management plan status and OSTI E-Link 2 metadata compliance are Unknown. IRB review is not applicable.

---

# ---- AI Usable ----

## AI Usage

Training, inference and evaluation are all allowed, and human review is not required. The data is unlabeled and suits unsupervised anomaly detection. It covers one cluster over five days and five hardware configurations, so models may not transfer to other hardware or workloads. Attribution under CC-BY-4.0 is required.

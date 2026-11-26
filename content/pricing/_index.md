+++
title = "Obelisk Cloud Pricing"
template = "pricing.html"

[[extra.plans]]
name = "Hobby"
price = 10
lead = "Up to 10 apps that suspend when idle, or one 256 MB app that is always on."
apps = "10"
vm_memory = "1 GB"
disk = "1 GB"
memory = "200 GB·h"
vcpu = "750 vCPU·h"
llm = "$2.00"
class_a = "300,000"
class_b = "300,000"
stored = "5 GiB"
transfer = "20 GiB"

[[extra.plans]]
name = "Pro"
price = 35
lead = "Up to 25 apps that suspend when idle, or four 256 MB apps that are always on."
apps = "25"
vm_memory = "2 GB"
disk = "2 GB"
memory = "800 GB·h"
vcpu = "3,000 vCPU·h"
llm = "$7.50"
class_a = "1,000,000"
class_b = "600,000"
stored = "10 GiB"
transfer = "60 GiB"

[[extra.allowances]]
key = "apps"
label = "Apps"
note = "Each app runs on its own VM."

[[extra.allowances]]
key = "vm_memory"
label = "Memory per VM"
note = "The largest VM size an app can use."

[[extra.allowances]]
key = "disk"
label = "Disk per VM"
note = "Holds the app's database and files."

[[extra.allowances]]
key = "memory"
label = "Memory"
note = "VM memory times running hours. A 256 MB VM running all month uses 186 GB·h."

[[extra.allowances]]
key = "vcpu"
label = "vCPU"
note = "Shared vCPUs times running hours. One vCPU running all month uses 744 vCPU·h."

[[extra.allowances]]
key = "llm"
label = "LLM credit"
note = "Spend on models through the built-in LLM integration."

[[extra.allowances]]
key = "class_a"
label = "Storage writes"
note = "Database replica uploads and listings."

[[extra.allowances]]
key = "class_b"
label = "Storage reads"
note = "Database replica downloads, for example on restore."

[[extra.allowances]]
key = "stored"
label = "Replica storage"
note = "Database replicas kept in object storage."

[[extra.allowances]]
key = "transfer"
label = "Transfer"
note = "Bytes the apps send: responses, replication and outbound requests."
+++

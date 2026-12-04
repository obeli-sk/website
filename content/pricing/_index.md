+++
title = "Obelisk Cloud Pricing"
template = "pricing.html"
draft = true # Publish when Cloud launches and the Free plan is available.

[[extra.plans]]
name = "Free"
price = 0
lead = "Two small apps that suspend when idle. No payment method needed."
apps = "2"
vm_memory = "256 MB"
disk = "1 GB"
memory = "50 GB·h"
vcpu = "200 vCPU·h"
llm = "$0.50 once"
class_a = "20,000"
class_b = "20,000"
stored = "1 GiB"
transfer = "5 GiB"
emails = "25"

[[extra.plans]]
name = "Hobby"
price = 10
lead = "Up to 8 apps that suspend when idle, or one 256 MB app that is always on."
apps = "8"
vm_memory = "1 GB"
disk = "1 GB"
memory = "200 GB·h"
vcpu = "750 vCPU·h"
llm = "$2.00"
class_a = "250,000"
class_b = "300,000"
stored = "5 GiB"
transfer = "20 GiB"
emails = "250"

[[extra.plans]]
name = "Pro"
price = 30
lead = "Up to 21 apps that suspend when idle, or four 256 MB apps that are always on."
apps = "21"
vm_memory = "2 GB"
disk = "2 GB"
memory = "800 GB·h"
vcpu = "3,000 vCPU·h"
llm = "$2.00"
class_a = "800,000"
class_b = "600,000"
stored = "10 GiB"
transfer = "60 GiB"
emails = "1,000"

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
note = "Holds the app's database and files. The database can use up to one quarter of this space."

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
note = "Monthly spend on models through the built-in LLM integration. Free gets a one-time credit for low-cost models, for GitHub accounts older than a year. For more, bring your own OpenRouter key."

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
note = "Outbound requests count at the base rate. Responses through Asia Pacific, Oceania or South America count twice, and responses through Africa or India count six times. North America and Europe are the base rate. Replication is free."

[[extra.allowances]]
key = "emails"
label = "Emails"
note = "Emails the apps send to the account owner. Daily caps: 10 on Free, 50 on Hobby, 200 on Pro. When used up, sends fail and apps keep running."
+++

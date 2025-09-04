# Домашнее задание к занятию "Отказоустойчивость в облаке" - `Белов Михаил`

---

### Задание 1

Содержание файла main.tf:

```
terraform {
	required_providers {
		yandex = {
			source = "yandex-cloud/yandex"
		}
	}
}

provider "yandex" {
  token     = "t1.9euelZqKxpHMlsnHm5GRi5SJxp6Kke3rnpWamZ2Xx8edyZeKzc_KkZiQnpzl8_c9TBs6-e9WURtv_d3z9316GDr571ZRG2_9zef1656VmpyOiseNjpSTjJSbi87JzZjL7_zF656VmpyOiseNjpSTjJSbi87JzZjL.nl6CR1YwWcPDpkkj6PK1FgyubNlxWDVxUVvR2fiGds7uLkOo99MLtQdzZ5PNMBWFroOqB9-3YdcZ6OthO_SICA"
  cloud_id  = "b1g42vvurfj7l2uclca3"
  folder_id = "b1grbnd43egs57caqic6"
  zone      = "ru-central1-b"
}

resource "yandex_compute_instance" "vm" {
	count = 2

  name        = "vm${count.index}"
  platform_id = "standard-v3"
  boot_disk {
		initialize_params {
			image_id = "fd87j6d92jlrbjqbl32q"		# ubuntu 22.04
			size 		 = 8
		}
	}
	
	network_interface {
		subnet_id = yandex_vpc_subnet.subnet1.id
		nat				= true
	}
	
	resources {
		cores	 = 2
		memory = 2
	}
	
#	metadata = { ssh-keys = "mike:${file("~/.ssh/id_ed25519.pub")}"}
  metadata = {
    user-data          = file("./cloud-init.yml")
    serial-port-enable = 1
  }
}

resource "yandex_vpc_network" "network1"{
	name = "network1"
}

resource "yandex_vpc_subnet" "subnet1" {
	name 						= "subnet1"
	v4_cidr_blocks 	= ["172.24.8.0/24"]
	network_id			= yandex_vpc_network.network1.id
}

resource "yandex_lb_target_group" "group1"{
	name = "group1"
	
	dynamic "target" {
		for_each = yandex_compute_instance.vm
		content {
			subnet_id = yandex_vpc_subnet.subnet1.id
			address = target.value.network_interface.0.ip_address				# target.value - номер каждой ВМ
		}
	}
}

resource "yandex_lb_network_load_balancer" "balancer1" {
	name 								= "balancer1"
	deletion_protection = "false"
	listener {
		name = "my-lb1"
		port = 80
		external_address_spec {
			ip_version = "ipv4"
		}
	}
	
	attached_target_group {
		target_group_id = yandex_lb_target_group.group1.id
		healthcheck {
			name = "http"
			http_options {
				port = 80
				path = "/"
			}
		}
	}
}

```

Статусы балансировщика и целевой группы:
![load_balancer-status](./img/load_balancer_status.png)
![target_group-status](./img/group_healthy.png)
Запросы curl к балансировщику:
![curl-requests](./img/curl_load-balancer.png)


---

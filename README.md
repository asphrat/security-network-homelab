# Security Network Homelab

Este projeto documenta a construção de um laboratório de redes e segurança com foco em infraestrutura, firewall, segmentação, hardening, logs e troubleshooting.

## Objetivo

Criar um ambiente controlado para estudar e demonstrar conceitos práticos de redes, segurança defensiva, administração Linux e análise de falhas.

## Tecnologias utilizadas

- Linux
- pfSense/OPNsense
- VirtualBox/Proxmox
- Ubuntu Server
- Nginx
- UFW
- Fail2ban
- Wireshark
- Bash

## Arquitetura

O ambiente é dividido em duas redes principais:

- LAN: rede interna de usuários e servidores internos
- DMZ: rede isolada para serviços expostos

## Conceitos praticados

- Endereçamento IP
- NAT
- Firewall
- Segmentação de rede
- SSH
- DNS
- DHCP
- Logs
- Hardening
- Troubleshooting
- Análise de tráfego

## Status

Em desenvolvimento.

## Próximos passos

- Implementar Wazuh
- Adicionar VPN WireGuard
- Criar dashboards de monitoramento
- Automatizar auditorias básicas com Bash

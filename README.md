# Geracao_de_Certificados

## Objetivo

Playbook para se gerar certificado. Atualmente, só converte de .cer para .pem.

## Como funciona

- `csr.yml`: playbook principal, roda a role de conversão conforme o tipo de certificado solicitado.
- `roles/certificado/main.yml`: converte o certificado `.cer` (DER) para `.pem` via `openssl x509`, e envia o resultado por e-mail.

## Uso

```bash
ansible-playbook csr.yml -e "certificado=pem cer=arquivo.cer cert_name=meucert email=destino@example.com" --ask-vault-pass
```

## Segurança

- `group_vars/all` já está protegido com Ansible Vault — mantido como está; descriptografe com `ansible-vault view/edit` usando a senha correta antes de editar.
- O relay de e-mail real (`relay-prd.orizon.local`), o domínio de e-mail real (`@orizon.com.br`) e o hostname real do GitLab interno (`riosa04.orizon.local`) genericizados, consistente com o mapeamento já usado em outros projetos desta migração.
- O README original era o template padrão do GitLab, ainda não preenchido — substituído por este README com o conteúdo real do projeto.
- **Observação (não corrigida, apenas documentada)**: `csr.yml` tem um bug de indentação YAML pré-existente (a task `include_role` está incorretamente indentada dentro do bloco anterior) e referencia uma role chamada `pem`, que não existe neste projeto — a role real presente é `roles/certificado`. O playbook, como está, não roda corretamente.

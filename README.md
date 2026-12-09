# Linux Projeto 1 — Infraestrutura como Código (IaC)

![Bash](https://img.shields.io/badge/Bash-Shell_Script-4EAA25?logo=gnubash&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-Ubuntu%20%7C%20Debian-FCC624?logo=linux&logoColor=black)

Script Bash que automatiza a criação de diretórios, grupos, usuários e permissões em um servidor Linux, simulando a estrutura de uma empresa com três departamentos. Projeto desenvolvido para o curso de Linux da DIO.

## Estrutura provisionada

| Departamento  | Grupo     | Diretório | Permissão | Usuários                    |
|---------------|-----------|-----------|-----------|-----------------------------|
| Administração | `GRP_ADM` | `/adm`    | `770`     | carlos, maria, joao         |
| Vendas        | `GRP_VEN` | `/ven`    | `770`     | debora, sebastiana, roberto |
| Secretaria    | `GRP_SEC` | `/sec`    | `770`     | josefina, amanda, rogerio   |
| Todos         | —         | `/publico`| `777`     | acesso livre                |

Cada diretório restrito pertence ao `root` e ao grupo do departamento, então só o grupo correspondente tem acesso.

## Como executar

```bash
git clone https://github.com/AmynadabeLRocha/linux-projeto1-iac.git
cd linux-projeto1-iac
chmod +x iac1.sh
sudo ./iac1.sh
```

> Requer Linux, `openssl` e privilégios de root. Recomendado testar em uma máquina virtual.

## O que o script faz

1. Cria os diretórios `/publico`, `/adm`, `/ven` e `/sec`
2. Cria os grupos `GRP_ADM`, `GRP_VEN` e `GRP_SEC`
3. Cria 9 usuários com home, shell Bash e senha criptografada, já associados ao seu grupo
4. Define proprietários e permissões com `chown` e `chmod`

## Verificação

```bash
ls -ld /publico /adm /ven /sec   # permissões
id carlos                        # grupos do usuário
sudo -u debora ls /adm           # esperado: Permission denied
```

## Observação

Projeto educacional: todos os usuários usam a senha padrão `Senha123`. Em produção, utilize senhas individuais e force a troca no primeiro login.

## Autor

**Amynadabe L. Rocha** — [@AmynadabeLRocha](https://github.com/AmynadabeLRocha)

**Amynadabe L. Rocha** — [@AmynadabeLRocha](https://github.com/AmynadabeLRocha)

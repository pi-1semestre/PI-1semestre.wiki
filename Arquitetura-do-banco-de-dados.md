# Documentação de Modelagem de Banco de Dados: Sistema de Gestão de Animais

## 1. Visão Geral do Projeto

O sistema foi concebido para centralizar o gerenciamento de animais em abrigos, conectando pets a características morfológicas, responsáveis administrativos e uma rede de voluntários. O projeto garante a rastreabilidade de comunicações através de logs de mensagens vinculadas a administradores.

## 2. Evolução dos Modelos de Dados

### 2.1 Modelo Conceitual (Entidades e Relacionamentos)

Esta camada de alto nível estabelece a base semântica do sistema:

* **Entidades Fortes:** Animais, Administradores, Voluntários e Mensagem.
* **Normalização:** Utiliza entidades de domínio (Pelagem, Espécies, Porte, Sexo) para evitar redundâncias, permitindo que cada animal pertença a uma categoria específica (1:N).
* **Gestão:** Administradores gerenciam animais (N:1), enquanto voluntários são integrados ao sistema de comunicação por e-mail.
<img width="1151" height="820" alt="PI1sem drawio (1)" src="https://github.com/user-attachments/assets/abc2d5f2-2eae-4f5a-89d9-e718c6ddd176" />


### 2.2 Modelo Lógico (Estrutura e Tipos)

A transição para o modelo lógico refinou os tipos de dados para assegurar a consistência:

* **Padronização:** Adoção de `long` para identificadores, `varchar` para textos, `int` para idades e `boolean` para status de disponibilidade.
* **Chaves:** Identificação explícita de chaves primárias (PK) e estruturação de chaves estrangeiras (FK) para ligar as entidades de domínio à tabela principal `animais`.
<img width="781" height="908" alt="PI-1SEMESTRE-logico drawio (1)" src="https://github.com/user-attachments/assets/ec42919b-5c7c-4562-bd75-85d589b5759f" />

### 2.3 Modelo Físico (Implementação SQL)

A implementação física concretiza o banco de dados relacional:

* **Nomenclatura:** Padronização com o prefixo `tb_` (ex: `tb_animal`, `tb_administrador`).
* **Integridade:** A tabela `tb_animal` atua como o núcleo, centralizando todas as chaves estrangeiras (`tb_especie`, `tb_porte`, `tb_pelagem`, `tb_genero`, `tb_administrador`), o que garante a integridade referencial.
* **Observação técnica:** Identificou-se uma divergência no campo `idade` entre o modelo lógico (`int`) e o físico (`varchar`), que deve ser padronizado para `INT` para otimizar consultas.
<img width="1161" height="728" alt="Captura de tela 2026-06-11 201440" src="https://github.com/user-attachments/assets/87ed76d4-117e-4258-822d-44135b21947a" />

## 3. Dicionário 
de Dados Resumido

| Tabela | Função Principal | Principais Campos |
| --- | --- | --- |
| `tb_animal` | Cadastro de pets | `id_animal` (PK), `nome`, `idadeAnimal`, `disponivel` |
| `tb_administrador` | Gestão do sistema | `id_adm` (PK), `email`, `senha` |
| `tb_voluntario` | Colaboradores | `idvoluntarios` (PK), `nome`, `idade`, `email` |
| `tb_mensagem` | Logs de feedback | `id_mensagem` (PK), `mensagem`, `nomeAnimal` |

## 4. Análise de Qualidade e Arquitetura

1. **Normalização (3FN):** A estrutura está na 3ª Forma Normal, com atributos multidimensionais isolados em tabelas de suporte, facilitando a escalabilidade.
2. **Escalabilidade:** Novas categorias (espécies, portes) podem ser adicionadas sem impacto na estrutura central da tabela `tb_animal`.
3. **Segurança:** A separação lógica entre `administrador` e `voluntário` possibilita a implementação eficiente de Controle de Acesso (ACL) para diferentes perfis de usuários.
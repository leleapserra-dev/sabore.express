# Sabor Express 🍽️

Aplicação de terminal em Python para gerenciar restaurantes. Pelo menu, é possível cadastrar novos restaurantes, listar todos com sua categoria e status, e ativar ou desativar cada um.

## Funcionalidades

- **Cadastrar restaurante:** informa o nome e a categoria. O restaurante novo entra na lista como *desativado*.
- **Listar restaurantes:** mostra uma tabela com nome, categoria e status (ativado ou desativado).
- **Alternar estado do restaurante:** ativa um restaurante desativado, ou desativa um ativado, a partir do nome.
- **Finalizar app:** encerra o programa.

## Tecnologias utilizadas

- Python 3
- Módulo `os` (biblioteca padrão)

## Como executar

1. Tenha o Python 3 instalado. Para conferir, rode no terminal:
   ```bash
   python --version
   ```
2. Baixe ou clone este repositório:
   ```bash
   git clone https://github.com/SEU-USUARIO/sabor-express.git
   cd sabor-express
   ```
3. Execute o programa (troque `app.py` pelo nome do seu arquivo):
   ```bash
   python app.py
   ```

> **Atenção:** o programa usa o comando `cls` para limpar a tela, que funciona no **Windows**. No Linux e no macOS, o comando equivalente é `clear`.

## Como usar

Ao iniciar, o menu principal aparece:

```
Sabor Express

1. Cadastrar restaurante
2. Listar restaurantes
3. Alternar estado do restaurante
4. Finalizar app
```

Digite o número da opção desejada e aperte Enter. Depois de cada ação, o programa pede uma tecla para voltar ao menu.

### Exemplo de listagem

```
Nome do restaurante    | Categoria            | Status
- Praça                | Japonesa             | desativado
- Pizza Suprema        | Pizza                | ativado
- Cantina              | Italiano             | desativado
```

## Estrutura do código

| Função | O que faz |
| --- | --- |
| `main()` | Limpa a tela e mostra o menu principal |
| `exibir_nome_do_programa()` | Mostra o nome do programa |
| `exibir_opcoes()` | Mostra as opções do menu |
| `escolher_opcao()` | Lê a opção digitada e chama a função certa |
| `cadastar_novo_restaurante()` | Cadastra um restaurante novo |
| `listar_restaurantes()` |

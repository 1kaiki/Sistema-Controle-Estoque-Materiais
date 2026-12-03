# Material Inventory Control System

A terminal application in Python for managing a material inventory: register items, record stock in and out, edit, search and generate a report with the total inventory value and low-stock alerts.

> Final project for the Programming for Engineering course in the Software Engineering degree at UNISATC (2026). The program's interface is in Portuguese.

## Features

- **Register materials** with name, category, quantity, price and unit of measure, without allowing duplicate names
- **List** all registered materials
- **Search** a material by name (case-insensitive)
- **Record stock in and out**, with validation so outgoing stock never exceeds the available balance
- **Update** a material's price, name, quantity or category
- **Remove** a material from the inventory
- **Inventory report** with the number of materials, the total inventory value (quantity × price) and alerts for materials with fewer than 10 units

Every field is validated: name is required, and quantity and price cannot be negative.

## Sample usage

```
=============MENU PRINCIPAL=============
1 - Cadastrar material
2 - Listar materiais
3 - Buscar material
4 - Editar estoque
5 - Relatório do estoque
0 - Sair
Digite qual opção você deseja:
```

Edit inventory menu:

```
-----------MENU EDITAR ESTOQUE------------
1 - Registrar entrada de estoque
2 - Registrar saída de estoque
3 - Atualizar o material
4 - Remover material
0 - Sair
```

## Tech stack

- Python 3.10 or newer (uses `match`/`case`)
- Lists and dictionaries to keep the materials in memory

## How to run

Requirement: Python 3.10 or newer.

```bash
git clone https://github.com/1kaiki/Sistema-Controle-Estoque-Materiais.git
cd Sistema-Controle-Estoque-Materiais
python main.py
```

Data is kept in memory while the program is running and is lost when it closes.

## Author

**Kaiki Pereira Mariano**: [LinkedIn](https://www.linkedin.com/in/kaiki-mariano) · [GitHub](https://github.com/1kaiki)

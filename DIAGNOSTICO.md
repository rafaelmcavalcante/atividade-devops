# Diagnóstico

## Agente e modelo

OpenCode — DeepSeek V4.1 Flash 1214 (`deepseek/deepseek-flash`), com diagnóstico e proposta de correção delegados a um subagente do OpenCode (mesmo modelo) e revisão/validação feitas na sessão principal.

## Trecho do log entregue ao agente

```text
tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
========================= 1 failed, 6 passed in 0.04s ==========================
```

## Causa apontada pelo agente

`loja/relatorio.py` usava `datetime.fromtimestamp(criado_em)` sem informar o fuso horário, então a data era extraída no fuso local da máquina que executava o código. Na máquina local (`America/Fortaleza`, UTC-3), o pedido de 01:30 UTC de 2 de março caía em 1º de março; no runner do GitHub Actions (UTC), caía em 2 de março, quebrando o teste que espera o dia da loja em Campina Grande.

## A causa estava certa?

Sim. Verifiquei com o código original que, para o instante `2026-03-02 01:30 UTC`, `datetime.fromtimestamp` sem fuso retorna `2026-03-02` com `TZ=UTC` e `2026-03-01` com `TZ=America/Fortaleza`, reproduzindo o resultado do log do runner. Depois da correção, `ruff check .` e `pytest` passaram com `TZ=UTC`, `TZ=America/Fortaleza`, `TZ=Asia/Tokyo` e `TZ=Pacific/Honolulu`.

## Correção aplicada

Em `loja/relatorio.py`, a data do pedido passou a ser calculada explicitamente no fuso da loja com `ZoneInfo("America/Fortaleza")`, usando `datetime.fromtimestamp(criado_em, tz=FUSO_LOJA)`. Também adicionei `tzdata>=2024.1` em `requirements.txt` para garantir a base de fusos em máquinas sem o pacote do sistema (por exemplo, Windows). Nada em `tests/` foi alterado. A proposta do subagente foi aceita; a única complementação foi a dependência `tzdata` para portabilidade.

# Um mesmo VQE em três níveis de programação quântica

O algoritmo VQE encontra a menor energia de H = Z₀Z₁ + X₀ + X₁ com o mesmo circuito escrito de três formas: portas em **Qiskit**, pulsos em **OpenPulse** (simulados no QuTiP) e portas em **PennyLane**. O notebook também converte o circuito entre formatos, aplica mitigação de erro e compara as abordagens.

Trabalho da unidade curricular Práticas em Computadores Quânticos, da especialização em Computação Quântica do SENAI CIMATEC.

## Resultado

Energia exata: −√5 ≈ −2,2361.

| Abordagem | Energia | Fidelidade |
| --- | --- | --- |
| Qiskit | −2,2361 | 1 |
| PennyLane | −2,2361 | 1 |
| Pulsos | −2,2355 | 0,9998 |
| Pulsos com T1 e T2 | −2,2270 | 0,9964 |

- **As conversões por OpenQASM preservam o circuito**, desde que se trate a ordem dos qubits, que é inversa entre Qiskit e PennyLane.
- **A correção de leitura foi a mitigação mais eficaz:** reduziu o erro na energia de 0,158 para 0,024.

![Convergência do VQE e mitigação de erro](convergencia_e_mitigacao.png)

**Tudo é simulação.** Os parâmetros dos pulsos são típicos e assumidos, exceto T1 e T2, e o cenário de ruído da mitigação foi escolhido para tornar o efeito visível.

## Como executar

Testado com Python 3.12. A execução leva cerca de um minuto.

```
pip install -r requirements.txt
jupyter notebook codigos/vqe_tres_niveis.ipynb
```

## Conteúdo

- `codigos/`: notebook com as três implementações, as conversões e a análise
- `relatorio/`: notebook em PDF

## Autor

José Borges do Carmo Neto ([@borgesjose](https://github.com/borgesjose))

Trabalho anterior da mesma disciplina: [ghz-ibm-quantum](https://github.com/borgesjose/ghz-ibm-quantum)

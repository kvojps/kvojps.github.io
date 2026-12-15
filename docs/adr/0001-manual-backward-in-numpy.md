# Backward à mão, camada por camada, em NumPy

As redes neurais e o Transformer do currículo são implementados em NumPy puro, com `forward` e `backward` escritos à mão em cada camada (estilo CS231n), até treinar um GPT minúsculo. Sem autograd. "Do zero" é o objetivo final do plano, e o backward de cada camada (incluindo atenção, softmax e layernorm) é ele mesmo um conceito que vale um post. Isso explica por que os Módulos 6–7 são maiores que os cursos que servem de fonte: Karpathy e d2l.ai usam PyTorch, então portar o código e derivar o backward é trabalho autoral.

## Considered Options

- **Autograd de tensores próprio em NumPy** (um "micrograd vetorizado"), reusado no Transformer: descartado porque traz trabalho de engenharia que não ensina matemática nova.
- **Forward em NumPy, treino em PyTorch**: descartado porque não cumpre o "do zero".

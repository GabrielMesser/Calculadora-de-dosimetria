def calcular_dosimetria():
    print("=" * 60)
    print("  SISTEMA AUTOMATIZADO DE DOSIMETRIA DE PENA (ART. 68, CP)  ")
    print("=" * 60)

    # 1ª FASE: Pena-base (Circunstâncias Judiciais - Art. 59)
    print("\n--- 1ª FASE: Circunstâncias Judiciais (Art. 59 do CP) ---")
    try:
        pena_minima = float(input("Digite a pena MÍNIMA cominada ao delito (em anos): "))
        pena_maxima = float(input("Digite a pena MÁXIMA cominada ao delito (em anos): "))
    except ValueError:
        print("Erro: Insira valores numéricos válidos.")
        return

    intervalo = pena_maxima - pena_minima
    # Fração padrão jurisprudencial de 1/8 por circunstância desfavorável sobre o intervalo da pena
    fracao_art59 = intervalo / 8

    print("\nResponda com 'S' para Sim e 'N' para Não:")
    circunstancias = [
        "Culpabilidade acentuada?",
        "Antecedentes criminais?",
        "Conduta social desfavorável?",
        "Personalidade voltada para o crime?",
        "Motivos do crime reprováveis?",
        "Circunstâncias do crime graves?",
        "Consequências do crime extrapenais?",
        "Comportamento da vítima NÃO contribuiu para o crime?"
    ]

    desfavoraveis = 0
    for idx, circ in enumerate(circunstancias, 1):
        resp = input(f" {idx}. {circ} ").strip().upper()
        if resp == 'S':
            desfavoraveis += 1

    pena_base = pena_minima + (desfavoraveis * fracao_art59)
    if pena_base > pena_maxima:
        pena_base = pena_maxima

    print(f"\n>> Pena-base fixada em: {pena_base:.2f} anos.")

    # 2ª FASE: Atenuantes e Agravantes (Arts. 61 a 65 do CP)
    print("\n--- 2ª FASE: Agravantes e Atenuantes ---")
    try:
        agravantes = int(input("Quantidade de agravantes presentes (ex: Reincidência): "))
        atenuantes = int(input("Quantidade de atenuantes presentes (ex: Confissão, Menoridade): "))
    except ValueError:
        print("Erro: Insira números inteiros.")
        return

    # Fração padrão jurisprudencial de 1/6 por circunstância sobre a pena-base
    for _ in range(agravantes):
        pena_base += pena_base / 6
    for _ in range(atenuantes):
        pena_base -= pena_base / 6

    # A segunda fase não pode reduzir a pena abaixo do mínimo legal (Súmula 231 do STJ)
    if pena_base < pena_minima:
        pena_base = pena_minima
    elif pena_base > pena_maxima:
        pena_base = pena_maxima

    print(f">> Pena provisória fixada em: {pena_base:.2f} anos.")

    # 3ª FASE: Causas de Aumento e Diminuição (Majorantes e Minorantes)
    print("\n--- 3ª FASE: Causas de Aumento e Diminuição ---")
    
    # Exemplo simplificado de aplicação direta de frações
    confirma_aumento = input("Há causa de aumento de pena (Majorante)? (S/N): ").strip().upper()
    if confirma_aumento == 'S':
        try:
            denominador_aumento = float(input("Digite o denominador da fração de aumento (ex: para 1/3, digite 3): "))
            pena_base += pena_base / denominador_aumento
        except ValueError:
            print("Valor inválido. Pulando aumento.")

    confirma_diminuicao = input("Há causa de diminuição de pena (Minorante)? (S/N): ").strip().upper()
    if confirma_diminuicao == 'S':
        try:
            denominador_diminuicao = float(input("Digite o denominador da fração de diminuição (ex: para 1/2, digite 2): "))
            pena_base -= pena_base / denominador_diminuicao
        except ValueError:
            print("Valor inválido. Pulando diminuição.")

    print("\n" + "=" * 60)
    print(f"  PENA FINAL FIXADA: {pena_base:.2f} anos  ")
    print("=" * 60)

if __name__ == "__main__":
    calcular_dosimetria()

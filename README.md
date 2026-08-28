import time
import math
import random

def simular_buraco_minhoca():
    print("=" * 80)
    print("      INICIALIZANDO ALGORITMO DE SIMULAÇÃO QUÂNTICA DE BURACO DE MINHOCA      ")
    print("================================================================================")
    print("Sistemas Integrados: MHD (Magneto-Hidrodinâmica) | M.A.S.M. | SROS")
    print("Fase A: Abertura (Nave A) -> Segundos 0 a 50")
    print("Fase B: Expansão Manual (Nave B) -> Segundos 51 a 100")
    print("=" * 80)
    time.sleep(2)

    # Condições iniciais do Espaço-Tempo
    velocidade = 0.0          # % da velocidade da luz (c)
    temperatura = 2.73        # Kelvin (Fundo cósmico)
    raio = 0.0                # Metros
    comprimento = 1500.0      # Comprimento inicial do gargalo (m)
    pressao = 0.0             # Exapasicais (EPa)
    
    # Métricas dos Sistemas da IA
    estabilidade_mhd = 100.0  # %
    coerencia_masm = 100.0    # %
    fluxo_sros = 0.0          # TeraWatts (TW)

    print(f"{'Tempo (s)':<10} | {'Fase':<8} | {'Raio (m)':<10} | {'Circunf. (m)':<13} | {'Temp. (K)':<12} | {'MHD (%)':<8} | {'MASM (%)'}")
    print("-" * 80)

    for t in range(0, 101):
        # --- FASE A: NAVE A ABRE O PORTAL ---
        if t <= 50:
            fase = "Nave A"
            # Expansão inicial gradual até raio de ~50m
            raio = (t / 50.0) * 50.0
            velocidade = (t / 50.0) * 15.0 # Aceleração das partículas no horizonte
            
            # Curva de temperatura atinge o primeiro pico térmico
            temperatura = 2.73 + (1.2e9 * (1 - math.exp(-t/10.0)))
            pressao = (t / 50.0) * 5.0
            
            # IA monitorando estabilidade
            estabilidade_mhd = 60.0 + (t * 0.76) # Sobe até ~98%
            coerencia_masm = 100.0 - (t * 0.2)   # Degrada levemente com a distorção
            fluxo_sros = 150.0 * math.sin(t / 5.0) + 200.0

        # --- FASE B: NAVE B ASSUME E EXPANDE O PORTAL VIA PAINEL ---
        else:
            fase = "Nave B"
            if t == 51:
                print("\n[COMANDO] Nave B assumiu o controle. Acionando botões de expansão no painel...\n")
                time.sleep(1)
            
            # Expansão abrupta do raio de 50m para 500m
            fator_expansao = (t - 50) / 50.0
            raio = 50.0 + (fator_expansao * 450.0)
            velocidade = 15.0 + (fator_expansao * 45.0) # Sobe para 60% de c
            
            # Segundo pico térmico e salto de pressão devido à compressão métrica
            temperatura = 1.2e9 + (fator_expansao * 2.7e9) + random.uniform(-1e7, 1e7)
            pressao = 5.0 + (fator_expansao * 45.0)
            
            # M.A.S.M sofre flutuação crítica pelo estresse geométrico
            if 51 <= t <= 65:
                coerencia_masm = 90.0 - ((t - 50) * 1.5) # Queda rápida até ~70%
                # IA reage aplicando MHD para conter o plasma
                estabilidade_mhd = 98.0 - random.uniform(1.0, 3.0)
            else:
                # IA corrige a curvatura e estabiliza o sistema
                coerencia_masm = 70.0 + ((t - 65) * 0.85) # Recuperação
                estabilidade_mhd = 95.0 + ((t - 65) * 0.1)
                # O comprimento do gargalo é comprimido para otimizar a travessia
                comprimento = 1500.0 - ((t - 65) * 34.2) 

            fluxo_sros = 500.0 + (250.0 * math.cos(t / 3.0))

        # Cálculos Geométricos Derivados
        largura = raio * 2
        circunferencia = 2 * math.pi * raio

        # Exibição dos dados a cada 5 segundos para não sobrecarregar a tela
        if t % 5 == 0 or t == 51 or t == 100:
            print(f"{t:<10} | {fase:<8} | {raio:<10.1f} | {circunferencia:<13.1f} | {temperatura:<12.2e} | {estabilidade_mhd:<8.1f} | {coerencia_masm:.1f}%")
        
        # Simula o processamento em tempo real (reduza para 0.01 para execução instantânea)
        time.sleep(0.05)

    print("=" * 80)
    print("                                SIMULAÇÃO CONCLUÍDA                               ")
    print("================================================================================")
    print(f"Status Final do Portal - Raio: {raio:.1f}m | Circunferência: {2*math.pi*raio:.1f}m")
    print(f"Gargalo Espaço-Temporal Comprimido para: {comprimento:.1f}m (Pronto para travessia)")
    print(f"Estabilidade MHD: {estabilidade_mhd:.1f}% | Coerência M.A.S.M: {coerencia_masm:.1f}%")
    print("=" * 80)

# Executa o algoritmo
if __name__ == "__main__":
    simular_buraco_minhoca()

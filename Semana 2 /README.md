# Semana 2: Processos, Sensores e Transdutores

## 1. Objetivo do Protótipo
Construir uma estação de monitorização que integre uma entrada discreta (botão), uma entrada analógica contínua (potenciómetro) e uma medição de temperatura (DHT22), atuando sobre um LED e classificando estados de processo.

---

## 2. Mapa de Pinos e Ligações
* **BTN (Pushbutton):** Pino `D2` e `GND` (usa `INPUT_PULLUP`, acionado em `LOW`).
* **LED:** Pino `D8` e `GND` (em série com resistência de 220 Ω).
* **POT (Potenciómetro):** Pino `A0` (alimentado por `5V` e `GND`).
* **DHT22:** Pino `D4` (alimentado por `5V` e `GND`).

---

## 3. Regras de Classificação (Prioridade)
1. **FALHA DE SENSOR:** Se a temperatura for inválida (`NaN`).
2. **ALARME:** Se Temperatura >= 40 °C **OU** Pot

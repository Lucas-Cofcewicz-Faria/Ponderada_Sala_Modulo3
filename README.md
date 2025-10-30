## Ponderada Sinaleira
### Lucas Faria
### 30/10/2025

### Descrição
Nessa ponderada, criei um sistema no arduino que simula o funcionamento de um semáforo (sinaleira) com três cores: vermelho, amarelo e verde. O sistema controla o tempo de cada cor e permite a configuração dos intervalos de tempo para cada fase do semáforo. Além disso, implementei uma tela que mostra o estado atual do semáforo e o tempo restante para a próxima mudança de cor.

### Vídeo Demonstrativo
[Link para o vídeo demonstrativo](https://drive.google.com/file/d/1r0wVGE-6zuyxbQFMEPn5Kl1CYYj3FO7h/view?usp=sharing)

### Código Fonte
```cpp
// Inclui Bibliotecas
#include <Wire.h> 
#include <LiquidCrystal_I2C.h> // Utilizada pelo LCD

// Pins do LED
const int RED_LED_PIN = 9;
const int YELLOW_LED_PIN = 8;
const int GREEN_LED_PIN = 7;

// Timing em segundos
const int RED_TIME = 6;
const int YELLOW_TIME = 2;
const int GREEN_TIME = 4;

// Inicializa o LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);  

// Funcao De Start
void setup() {
  pinMode(RED_LED_PIN, OUTPUT);
  pinMode(YELLOW_LED_PIN, OUTPUT);
  pinMode(GREEN_LED_PIN, OUTPUT);

  // Inicializa o LCD
  lcd.init();
  lcd.backlight();
  
  // Startup
  lcd.setCursor(0, 0); 
  lcd.print("Sinaleira");
  lcd.setCursor(0, 1);
  lcd.print("System On");
  delay(2000); 
}

// Loop Principal
void loop() {
  
  // Roda as luzes usando um ponteiro
  handleGreenLight(&lcd);
  handleYellowLight(&lcd);
  handleRedLight(&lcd);
}

/**
 * @brief 
 * @param lcdPtr 
 */

// Funcao Luz Verde
void handleGreenLight(LiquidCrystal_I2C* lcdPtr) {
  digitalWrite(GREEN_LED_PIN, HIGH);
  digitalWrite(YELLOW_LED_PIN, LOW);
  digitalWrite(RED_LED_PIN, LOW);
  displayCountdown("GREEN LIGHT", GREEN_TIME, lcdPtr);
}

/**
 * @brief 
 * @param lcdPtr 
 */

// Funcao Luz Amarela
void handleYellowLight(LiquidCrystal_I2C* lcdPtr) {
  digitalWrite(GREEN_LED_PIN, LOW);
  digitalWrite(YELLOW_LED_PIN, HIGH);
  digitalWrite(RED_LED_PIN, LOW);
  displayCountdown("YELLOW LIGHT", YELLOW_TIME, lcdPtr);
}

/**
 * @brief 
 * @param lcdPtr 
 */

 // Funcao Luz Vermelha
void handleRedLight(LiquidCrystal_I2C* lcdPtr) {
  digitalWrite(GREEN_LED_PIN, LOW);
  digitalWrite(YELLOW_LED_PIN, LOW);
  digitalWrite(RED_LED_PIN, HIGH);
  displayCountdown("RED LIGHT", RED_TIME, lcdPtr);
}

/**
 * @brief 
 * @param lightName 
 * @param duration 
 * @param lcdPtr
 */

 // Funcao Atualizar LCD
void displayCountdown(const char* lightName, int duration, LiquidCrystal_I2C* lcdPtr) {
  

  lcdPtr->clear(); 
  
  for (int i = duration; i > 0; i--) {
    lcdPtr->setCursor(0, 0);
    lcdPtr->print(lightName);
    
    lcdPtr->setCursor(0, 1);
    lcdPtr->print("Time left: ");
    
    if (i < 10) {
      lcdPtr->print("0"); 
    }
    
    lcdPtr->print(i);
    lcdPtr->print("s ");
    
    delay(1000);
  }
}
``` 

### Feedbacks: 

| *Avaliador* | *Feedback* | *Nota* |
|-----------|----------|------|
| *Daniel Guilger* | Projeto completo, Lucas. Montagem correta e compreensível (4 pontos), temporização adequada (3 pontos), código bem estruturado com transições corretas (3 pontos). O painel LCD foi uma adição pertinente. | *10* |
| *Átila Neto* | Lucas, o teu projeto engloba todos os critérios requisitados pela professora Crishna. A montagem está organizada e funcionando (4 pontos), temporização também está de acordo com os critérios (3 pontos), acredito que o código está bem estruturado e utiliza ponteiros (3 pontos). | *10* |
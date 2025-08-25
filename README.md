#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>

// Configuración WiFi
const char* ssid = "Estudiantes";
const char* password = "educar_2018";

// Configuración del servidor
const char* serverURL = "http://10.0.10.127/optica/Recibe.php";

// Pin del sensor infrarrojo (sensor analógico como Sharp GP2Y0A21YK)
const int sensorPin = A0;  // Pin analógico para sensor IR

// Variables para el muestreo
const int SAMPLE_RATE = 20;  // 20 mediciones por segundo
const int INTERVAL_MS = 1000 / SAMPLE_RATE;  // 50ms entre mediciones
const int SAMPLES_PER_AVERAGE = 20;  // Número de muestras para promediar

float distances[SAMPLES_PER_AVERAGE];
int sampleIndex = 0;
unsigned long lastSampleTime = 0;
unsigned long lastSendTime = 0;
const unsigned long SEND_INTERVAL = 1000;  // Enviar cada 1 segundo

// Función para convertir lectura analógica a distancia (para sensor Sharp GP2Y0A21YK)
float analogToDistance(int analogValue) {
  // Voltaje de 0-3.3V mapeado a 0-4095
  float voltage = analogValue * (3.3 / 4095.0);
  
  // Fórmula para sensor Sharp GP2Y0A21YK (10-80cm)
  // Ajusta esta fórmula según tu sensor específico
  if (voltage < 0.4) return 80.0;  // Muy lejos
  if (voltage > 2.8) return 10.0;  // Muy cerca
  
  // Fórmula aproximada: distancia = 12.08 * (voltage^-1.058)
  float distance = 12.08 * pow(voltage, -1.058);
  return constrain(distance, 10.0, 80.0);
}

void setup() {
  Serial.begin(115200);
  
  // Inicializar array de distancias
  for (int i = 0; i < SAMPLES_PER_AVERAGE; i++) {
    distances[i] = 0;
  }
  
  // Conectar a WiFi
  WiFi.begin(ssid, password);
  Serial.print("Conectando a WiFi");
  
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }
  
  Serial.println();
  Serial.println("WiFi conectado!");
  Serial.print("Dirección IP: ");
  Serial.println(WiFi.localIP());
  
  Serial.println("Sistema iniciado. Tomando mediciones cada 50ms...");
}

void loop() {
  unsigned long currentTime = millis();
  
  // Tomar muestra cada 50ms (20 Hz)
  if (currentTime - lastSampleTime >= INTERVAL_MS) {
    // Leer sensor
    int analogValue = analogRead(sensorPin);
    float distance = analogToDistance(analogValue);
    
    // Almacenar en el array circular
    distances[sampleIndex] = distance;
    sampleIndex = (sampleIndex + 1) % SAMPLES_PER_AVERAGE;
    
    lastSampleTime = currentTime;
    
    // Debug: mostrar lectura actual
    Serial.print("Muestra ");
    Serial.print(sampleIndex);
    Serial.print(": ");
    Serial.print(distance);
    Serial.println(" cm");
  }
  
  // Enviar promedio cada segundo
  if (currentTime - lastSendTime >= SEND_INTERVAL) {
    float average = calculateAverage();
    sendDataToServer(average);
    lastSendTime = currentTime;
  }
}

float calculateAverage() {
  float sum = 0;
  int validSamples = 0;
  
  for (int i = 0; i < SAMPLES_PER_AVERAGE; i++) {
    if (distances[i] > 0) {  // Solo contar muestras válidas
      sum += distances[i];
      validSamples++;
    }
  }
  
  if (validSamples > 0) {
    return sum / validSamples;
  }
  return 0;
}

void sendDataToServer(float averageDistance) {
  if (WiFi.status() == WL_CONNECTED) {
    HTTPClient http;
    http.begin(serverURL);
    http.addHeader("Content-Type", "application/json");
    
    // Crear JSON con los datos
    StaticJsonDocument<200> doc;
    doc["sensor_id"] = "ESP32_IR_001";
    doc["timestamp"] = millis();
    doc["distance_cm"] = averageDistance;
    doc["samples"] = SAMPLES_PER_AVERAGE;
    
    String jsonString;
    serializeJson(doc, jsonString);
    
    // Enviar POST request
    int httpResponseCode = http.POST(jsonString);
    
    if (httpResponseCode > 0) {
      String response = http.getString();
      Serial.print("Respuesta del servidor (");
      Serial.print(httpResponseCode);
      Serial.print("): ");
      Serial.println(response);
      Serial.print("Promedio enviado: ");
      Serial.print(averageDistance);
      Serial.println(" cm");
    } else {
      Serial.print("Error en la petición HTTP: ");
      Serial.println(httpResponseCode);
    }
    
    http.end();
  } else {
    Serial.println("WiFi desconectado. Reintentando...");
    WiFi.reconnect();
  }
}

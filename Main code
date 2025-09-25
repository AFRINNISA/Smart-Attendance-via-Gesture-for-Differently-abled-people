from machine import Pin, ADC, PWM
import time
import dht
import network
import urequests
# import mat  

# ----- Sensor & Output Setup -----

# Initialize DHT11 sensor on GPIO16 (Pin 21 on the Pico)
dht_sensor = dht.DHT11(Pin(16))

# Microphone for voice detection using ADC on GPIO26 (Pin 31)
mic = ADC(Pin(26))

# LDR (light-dependent resistor) for light detection on GPIO27 (Pin 32)
ldr = ADC(Pin(27))

# LED to indicate low light condition on GPIO17
led_light = Pin(17, Pin.OUT)

# Buzzer on GPIO15 (Pin 20)
buzzer = PWM(Pin(15))
buzzer.freq(1000)  # Set buzzer frequency to 1kHz

# Student roll numbers list
roll_numbers = ["21CS001", "21CS002", "21CS003", "21CS004"]

# Variables for attendance and timing
attendance_count = 0
wifi_connected = False
last_attendance_time = 0
last_light_check = 0

# ----- WiFi Connection Setup -----

def connect_wifi(ssid, password):
    wlan = network.WLAN(network.STA_IF)
    wlan.active(True)
    wlan.connect(ssid, password)
    print("📶 Connecting to WiFi...")

    timeout = 10
    for _ in range(timeout):
        if wlan.isconnected():
            print("✅ Connected! IP:", wlan.ifconfig())
            return True
        print(f"⏳ Waiting for connection... Status: {wlan.status()}")
        time.sleep(1)

    print("❌ WiFi connection failed. Status:", wlan.status())
    return False

# ----- Buzzer Beep -----

def beep(duration=0.3):
    buzzer.duty_u16(30000)
    time.sleep(duration)
    buzzer.duty_u16(0)

# ----- Microphone Processing -----

def read_mic_average(samples=5, delay_ms=10):
    total = 0
    for _ in range(samples):
        total += mic.read_u16()
        time.sleep_ms(delay_ms)
    return total // samples  # Return average value

# ----- Light Sensor Processing -----

LIGHT_THRESHOLD = 50  # Lux threshold for low light

def read_light():
    adc_value = ldr.read_u16()
    try:
        resistance = 10000 * (65535 / adc_value - 1)
        lux = 500 / (resistance / 1000)  # Simplified conversion to lux
    except ZeroDivisionError:
        lux = 0
    return lux

# ----- Attendance Handling -----

def notify_teacher(temp, hum, student_roll):
    # This is a placeholder. Replace this with your actual notification logic (e.g., urequests.post)
    print(f"📨 Notification Sent: Temp={temp}°C, Humidity={hum}%, Student={student_roll}")

def mark_attendance(method):
    global attendance_count, last_attendance_time
    current_time = time.time()

    # Prevent duplicate attendance within 5 seconds
    if current_time - last_attendance_time < 5:
        return

    # Assign roll number or generate a fallback
    student_roll = roll_numbers[attendance_count] if attendance_count < len(roll_numbers) else f"21CSXXX{attendance_count+1}"
    attendance_count += 1
    last_attendance_time = current_time

    print(f"✅ Attendance marked by {method}: {student_roll}")
    beep()

    # Check health via DHT sensor (retry up to 3 times)
    for _ in range(3):
        try:
            dht_sensor.measure()
            time.sleep(0.1)
            temp = dht_sensor.temperature()
            hum = dht_sensor.humidity()
            print(f"🌡 Temp: {temp}°C | 💧 Humidity: {hum}%")

            if temp > 29:
                print("⚠ Fever Detected! Sending alert...")
                notify_teacher(temp, hum, student_roll)
            break  # Exit loop if successful

        except Exception as e:
            print("❌ DHT Retry Error:", e)
            time.sleep(1)

# ----- Main Loop -----

def run_attendance():
    print("📡 Smart Attendance System Ready!")
    if not wifi_connected:
        print("⚠ Running without WiFi (SMS alerts disabled)")

    while True:
        # 🎤 Voice Detection (for accessibility)
        mic_val = read_mic_average()
        print("🎤 Mic Value:", mic_val)
        if mic_val > 4000:
            print("🗣 Voice Detected (Blind/Disabled Student)")
            mark_attendance("Voice")

        # 💡 Light Detection every 5 seconds
        global last_light_check
        if time.time() - last_light_check >= 5:
            lux = read_light()
            print(f"💡 Light Level: {lux:.2f} lux")
            if lux < LIGHT_THRESHOLD:
                print("⚠ Low light detected!")
                led_light.on()
            else:
                led_light.off()
            last_light_check = time.time()

        time.sleep(0.5)

# ----- Start Program -----

wifi_connected = connect_wifi("your_wifi_ssid", "your_wifi_password")
run_attendance()

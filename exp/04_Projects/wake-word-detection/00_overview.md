## Thu âm
Thực chất microUSB:
- Micro diaphragm
-> Chuyển thành tín hiệu analog
- ADC
-> Tín hiệu số (digital samples)
-> gửi qua USB

MicroUSB -> (tín hiệu audio digital) -> Pi

**buffer** : vùng nhớ tạm của dữ liệu trong khi nó đang được truyền hoặc xử lý.
**frame** : overlapping windows trên một buffer liên tục được build từ nhiều **chunk**.
**chunk** : tín hiệu audio digital sẽ được OS (ALSA) lưu vào buffer trên Pi. và `read(chunk)` sẽ lấy ra 256 số samples mỗi lần.

	RATE = 48000
	CHUNK = 256
	stream = p.open(format=FORMAT,
	                channels=CHANNELS,
	                rate=RATE,
	                input=True,
	                frames_per_buffer=CHUNK)
	data = stream.read(CHUNK)

và thời gian lấy CHUNK có thể được tính bằng cách,
$$Time(ms)=\frac{CHUNK}{RATE}$$
và trong trước hợp này $\frac{256}{48000}=5.3(ms)$. Tức sau hệ thống sẽ lấy ra chunk có độ dài 5.3ms mỗi lần.

Ví dụ về một CHUNK có độ dài là 256 ở dạng int16.
	\[-38 -45 -42 -38 -45 -42 -39 -41 -35 -38 -34 -36 -37 -41 -39 -40 -39 -35
	 -41 -40 -42 -37 -39 -41 -38 -29 -32 -41 -35 -32 -28 -35 -34 -38 -32 -31
	 -32 -32 -35 -38 -38 -39 -37 -37 -36 -39 -26 -34 -29 -39 -34 -39 -27 -32
	 -23 -21 -16 -26 -22 -31 -32 -24 -28 -32 -26 -23 -25 -26 -26 -24 -25 -21
	 -17 -22 -26 -31 -31 -20 -22 -23 -26 -24 -21 -19 -24 -23 -18 -22 -29 -26
	 -26 -20 -13 -20 -22 -17 -25 -21 -19 -16 -28 -17 -15 -15 -12 -14  -9 -19
	 -25 -17 -13 -21 -12 -26 -25 -23 -24 -19 -24 -29 -26 -24 -18 -20 -21 -13
	 -15 -12 -16 -15 -20  -5 -13  -7 -13 -20 -12 -18  -7 -12  -8 -11 -11  -8
	 -10 -16 -11 -12 -22 -22  -8  -9 -21 -21 -15 -20 -13 -13 -16 -16 -18 -10
	 -12  -8 -14 -21 -20 -12 -16 -24 -28 -30 -18 -13 -18 -30 -20 -14 -19 -14
	 -27 -14 -15 -14 -18 -14 -20 -23 -14 -30 -20 -28 -31 -23 -17 -23 -13 -18
	 -30 -16 -20 -24 -20 -22 -18 -11 -16 -26 -19 -22 -20 -32 -23 -26 -19 -19
	 -28 -24 -26 -20 -28 -30 -33 -23 -29 -28 -29 -25 -23 -29 -27 -27 -37 -34
	 -27 -27 -26 -25 -24 -29 -33 -17 -26 -30 -27 -22 -24 -30 -27 -31 -31 -27
	 -26 -32 -36 -30\]

Chúng ta cần có **FFT**, để CNN học. Tại sao vậy?
Giả sử tôi muốn build voice detection, train với giọng nói của chính tôi, thì cần có pattern, và cần có model để học được pattern đó.
Mô hình thì dễ rồi, nhưng còn pattern thì sao?

CHUNK ở trên chỉ đang ở dạng waveform, tôi chưa thử. nhưng chatGPT bảo rằng dạng waveform pattern rất khó để model học, nên chúng ta cần áp dụng FFT để pattern (spectrogram) lộ rõ hơn, có đúng thực sự là như vậy?
-> Tôi sẽ bắt tay vào thử build một model detect wake word. Và đương nhiên là không chơi picovoice.

##### Pipeline hệ thống

        ┌──────────────────────────────┐
        │        TRAINING (PC)         │
        │                              │
        │  Audio Dataset               │
        │   ↓                          │
        │  Feature (log-mel)           │
        │   ↓                          │
        │  DS-CNN training             │
        │   ↓                          │
        │  Export (TFLite int8)        │
        └──────────────┬───────────────┘
                       │
                       ▼
        ┌──────────────────────────────┐
        │        INFERENCE (Pi)        │
        │                              │
        │  Mic stream                  │
        │   ↓                          │
        │  Ring buffer (1s)            │
        │   ↓                          │
        │  log-mel (streaming)         │
        │   ↓                          │
        │  DS-CNN (TFLite)             │
        │   ↓                          │
        │  Temporal smoothing          │
        │   ↓                          │
        │  Trigger logic               │
        │   ↓                          │
        │  → Orchestrator              │
        └──────────────────────────────┘

**Spectrogram** là waveform đã qua FFT xử lý, nó là time + frequency + magnitude.
**Waveform** thì đang ở miền thời gian (time domain), nó cần được chuyển sang miền tần số nhờ **FFT**, và sau đó Spectrogram biểu diễn nó.
-> Tại sao nó cần chuyển sang miền tần số?
Vì dữ liệu ban đầu ở dạng waveform chỉ là dạng tổng hợp (rất nhiễu), nên cần chuyển sang miền tần số nhờ **FFT**, nói cách khác là, nó phân tích thành các hàm sin cos khác nhau. Tổng của tất cả hàm sin cos đó là dạng waveform ban đầu.

Tôi sẽ thử cho model học waveform ban đầu và dạng đã qua xử lý FFT thử. Sau đó thử test.

### Waveform và Spectrogram
**Waveform**
![[waveform.png]]
**Spectrogram**
![[spectrogram.png]]
Nếu chỉ có độ lớn theo thời gian (dạng waveform) thì model học cái gì nhỉ? Haha? Tôi sẽ thử.

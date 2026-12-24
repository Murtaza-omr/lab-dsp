# LAB 07 — مختبر معالجة الإشارات الرقمية | Digital Signal Processing Lab

**المطور مرتضى / Developer Mortada** · MURTAZA ENGINEERING & TECHNOLOGY LABS

🔗 المعاينة Live Preview: https://murtaza-omr.github.io/lab-dsp/
📦 المستودع Repository: https://github.com/Murtaza-omr/lab-dsp
🏛️ المنصة الموحدة Unified Labs: https://murtaza-omr.github.io/murtaza-engineering-labs/
👤 منصة المطور Mortada Platform: https://murtaza-omr.github.io/

## الوصف
مختبر جامعي تفاعلي لمعالجة الإشارات الرقمية يعمل بالكامل في المتصفح بحسابات حقيقية:
- مولّد موجات Sine/Square/Triangle/Sawtooth بسلسلة فورييه بعدد توافقيات قابل للضبط، ضوضاء غاوسية اصطناعية موسومة وإزاحة DC.
- عيّنات Sampling وحد Nyquist وكشف طيّ التردد Aliasing مع التردد الظاهري f_alias=|f−round(f/fs)·fs|.
- FFT جذري-2 تكراري حقيقي مع نوافذ Hann/Blackman/Rectangular، طيف dB، كشف قمم، THD، RMS وعامل قمة.
- فلاتر FIR بنافذة sinc (Hamming/Blackman/Rectangular) Low/High/Band-pass بطول فردي وطور خطي وتأخير مجموعة، وفلاتر IIR Biquad بمعادلات RBJ (Low/High/Band-pass/Notch) مع Q وفحص استقرار من الأقطاب، واستجابة ترددية DTFT من المعاملات نفسها.
- SNR دخل/خرج مقابل المرجع النظيف مع محاذاة تأخير FIR.
- التفاف متقطع Convolution بتسلسلين قابلين للتحرير.
- تحليل ملف صوت حقيقي محلياً (Web Audio) مع STFT ومخطط طيفي Spectrogram، واستيراد CSV كعيّنات، وتشغيل الخرج المفلتر.
- تصدير CSV (t,x,y) وJSON (إعدادات ومؤشرات وقمم ومعاملات)، لوحة تحكم حية، مساعد صابونة AI، ثنائي اللغة عربي RTL/إنجليزي.

حدود النموذج: الإشارات المولّدة والضوضاء اصطناعية موسومة وليست قياسات؛ FFT جذري-2 فقط؛ IIR قسم biquad واحد؛ SNR مقابل المرجع المولّد فقط. التفاصيل داخل المختبر.

## طريقة الاستخدام
1. اختر شكل الموجة وf₀ والسعة والتوافقيات، وحرّك fs تحت ضعف f₀ لرؤية الطيّ.
2. راقب الطيف FFT والقمم وTHD في اللوحة.
3. صمّم فلتر FIR أو IIR وقارن الاستجابة وSNR قبل/بعد.
4. عدّل x وh في قسم الالتفاف.
5. ارفع ملف صوت للمخطط الطيفي أو CSV للتحليل، وشغّل الخرج المفلتر.
6. صدّر CSV/JSON.

## Description
An interactive university DSP lab running entirely in the browser with real computation: Fourier-series waveform generation (labelled synthetic noise), sampling/Nyquist/aliasing detection, iterative radix-2 FFT with windows, peak detection and THD, FIR windowed-sinc and RBJ IIR biquad filters with DTFT response and stability check, SNR vs the clean reference, discrete convolution, local audio-file STFT spectrogram, CSV import, filtered-audio playback, CSV/JSON export, live dashboard, Sabouna AI assistant, bilingual Arabic RTL/English.

## How to use
1. Pick waveform, f₀, amplitude and harmonics; drag fs below 2·f₀ to see aliasing.
2. Inspect the FFT spectrum, peaks and THD.
3. Design an FIR or IIR filter and compare response and SNR in/out.
4. Edit x and h in the convolution section.
5. Upload audio for the spectrogram or CSV for analysis; play the filtered output.
6. Export CSV/JSON.

## التواصل Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada

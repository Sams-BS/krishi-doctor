# Krishi Doctor (কৃষি ডাক্তার)

A website for farmers in Bangladesh. Choose a crop (Rice, Potato, Tomato or Mango), take a photo of the sick part, and optionally choose your district. The website shows the disease, how sure the model is, the weather risk, and which registered medicine to use and when it is safe to spray.

**Live:** https://sams-bs.github.io/krishi-doctor/

- The disease model (ConvNeXt-Tiny, ONNX) runs inside the phone's browser, so the photo never leaves the phone.
- Model file: https://huggingface.co/Sams72/crop-disease-models (`convnext_tiny.onnx` and `calibration_for_app.json`)
- Weather: Open-Meteo. Place names and map: OpenStreetMap.
- Medicine advice: our knowledge base of 37 classes (`data/knowledge_base.json`, made from the Excel by `tools/make_kb_json.py`).

## Files

```
index.html          page structure
css/style.css       colours, fonts and layout
js/config.js        all settings (model address, thresholds)
js/app.js           starting point: state, taps, runs a check
js/i18n.js          Bangla and English text
js/photo.js         reads the photo, blur and darkness check
js/model.js         runs the model, wrong-crop check, not-sure check
js/place.js         GPS point -> place name and map
js/weather.js       weather, disease risk, spray time
js/recommend.js     puts diagnosis + knowledge base + weather together
js/history.js       past results saved in this browser
js/ui.js            draws the screens
data/               knowledge base and the 64 districts
tools/              Excel -> knowledge_base.json
```

## Run on a laptop

Open the folder in VS Code and use the Live Server extension (double-clicking `index.html` does not work because the site uses JavaScript modules).

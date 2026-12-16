# SnapInventory

Turn a photograph into a checked inventory list you can download. In this three-hour introductory lab for BS Artificial Intelligence at SEECS, NUST, you wire a pretrained object detector into a Python web app, test your code, and deploy it online.

**[Open the lab handout (`LAB.md`) →](LAB.md)**

Everything runs in your browser with GitHub Codespaces and deploys to Streamlit Community Cloud—no local setup, webcam, API key, or paid plan is required. The pretrained model and sample photos are included.

![SnapInventory detecting office equipment such as chairs, monitors, a keyboard, books, and a potted plant in the main sample photo.](docs/completed-example.png)

---

## Project submission

*Students: complete this section after deploying your app (see Section 7 of `LAB.md`). Answer the three questions in your own words (1–2 lines each) without using AI tools.*

- **Live app:** *(paste your `https://...streamlit.app` link here)*
https://snapinventory-ngwwmkgbgigyfhhjlceasj.streamlit.app/

### Confidence threshold experiment

1. **Using the `Office equipment` sample photo, choose two confidence settings that produce different inventory results. What settings did you choose, and how did the detected objects and their counts change?**
   *Write your 1–2 line answer here.*
   ###minimum confidence = 0.35: the detected objects were less than when i changed minimum confidence to 0.25, at low threshold the system detects more objects, and at slightly higher threshold 0.35, the system detects a little less objects.

2. **Which function you implemented controls this behaviour, and how does it decide which detections to keep?**
   *Write your 1–2 line answer here.*
   ###filter_predictions(predictions, threshold)
   if item["confidence"] >= threshold:
   filtered.appead(item)
   ###It keeps detection based on the object's confidence, see if it is atleast that threshold and then detects the object.

3. **In a real warehouse, store, or lab inventory system, what practical problem could happen if this threshold were set too low or too high?**
   *Write your 1–2 line answer here.*
   ###if the threshold is too low, the model predicts more objects, which means the system accepts even the weak predictions.
   ###if the threshold is too high,the model shows less predictions, the system accepts only confident predictions

## User Story
- User enters the website address in their phone/computer.
  - Q: How do we handle mobile vs regular website in frontend?
  - Q: Where do we get domain name?
    - Some free sites like netlify give you a subdomain, but they don't support python
    - Regular domain name is $10 a year. Can use clouflare to manage that + DNS, or your cloud provider.
- User goes to website (Alzheimer Screening Tool?), which gives overview and instructions.
- User sees picture, and hits the record button.
  - Q: The model has a fixed number of tokens (like 200 I think?), so we should probably cap the recording time?
  - Q: How to get microphone access in browser?
- Some sort of spinning/thinking thing pops up, then the score appears
  - Q: Should this be a binary score? (yes/no) Or should we show confidence level?

## Architecture

### Frontend
- JS is the standard choice (using a framework like React/Vue/etc.) These frameworks are the most flexible and powerful. Cons: how many people on the team know JS?
- [Streamlit](https://streamlit.io/) looks pretty cool, there's even a [audio recording API](https://docs.streamlit.io/develop/api-reference/widgets/st.audio_input). Our application is very simple and this lets us get going very quickly. Considering that everything else is in Python too I think this is a very interesting option.
- [Gradio](https://www.gradio.app/) is another choice, has integration with ML frameworks. Also seems to work with voice.

### Backend
- **Reverse Proxy**: Caddy can handle TLS automatically. It will listen on ports 80 and 443 (encrypted), and then re-direct the traffic to Python server (usually listening on 8080). (May not be needed if using Streamlit/Gradio)
- For Python:
  - **REST Server**: Flask is popular and very simple. FastAPI is the new kid on the block (async!) but [this comment](https://news.ycombinator.com/item?id=43446309) speaks the truth. I recommend flask.
  - **Speech Recognition**: Idk, maybe [this](https://thepythoncode.com/article/using-speech-recognition-to-convert-speech-to-text-python)
  - **Model Evaluation**: Insert our code here plz

```mermaid
flowchart LR
    User --> Main
    subgraph Frontend
    Main[Landing Page] --> MediaRecorder -- mp3 --> Client
    end

    subgraph Backend
    Client -- TLS --> Caddy --> Flask
        subgraph Python
        Flask --> Voice2Text[Speech Recognition] --> Model[Model Evaluation]
        end
    end
```

## Deployment:
- The regular way is to rent a VPS server (e.g. [Hetzner](https://www.hetzner.com/cloud/) is dirt cheap), and then install Linux. Maybe there are fancier cloud ways?? Free credits? Stuff we can get from the U of A for students?
- [Hugging Face Spaces](https://huggingface.co/docs/hub/spaces) does it all for freeeeee.
- systemd services are trivial to setup, scp the python files over and then restart.
- Can add Docker if people want to learn it.

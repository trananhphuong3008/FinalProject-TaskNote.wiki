- [Sequence diagram](#Sequence diagram)

## Sequence diagram
 When User send to get video data, Controller will send request to Model to get fresh data and Model return json array, while View return result view(), from that it return response to Client. Finally, in processing of create, update and delete video(CUD video), Controller receives a request from Client and sends data to Model, then Model gets the result back to it. If input valid is true, the View will show success. Otherwise, it is false, the View will fail.

      ![image](https://user-images.githubusercontent.com/75055731/161110461-6e4f0a7a-2253-4e51-9e0e-fab3014aa5b7.png)

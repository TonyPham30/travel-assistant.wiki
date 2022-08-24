# 1. Install autoComplete.js to sdk kore ai
* Create file autoComplete.min.js in the UI/libs and copy content in path: https://cdn.jsdelivr.net/npm/@tarekraafat/autocomplete.js@10.2.7/dist/autoComplete.min.js
* Create file autoComplete.min.css in the UI/libs and copy content in path:https://cdn.jsdelivr.net/npm/@tarekraafat/autocomplete.js@10.2.7/dist/css/autoComplete.min.css
* Import 2 files libs/autoComplete.min.js and libs/autoComplete.min.css to index_widgets_chat.html
# 2. In the sdk Kore ai
* Open **chatWindow.js**
* Create **prototype** functions **stopAutoComplete** and **searchLocation** like below:
* Function **stopAutoComplete**

```
chatWindow.prototype.stopAutocomplete = function () {
      var me = this
      if (me.isInputAutocomplete) {
          me.isInputAutocomplete = false
          $('.chatInputBox').autocomplete('destroy')
          $('.chatInputBox').removeClass('isInputAutocomplete')
      }
}
```
* Function **searchLocation**.

```
 chatWindow.prototype.searchLocation = function () {
               const me= this;
                me.autoCompleteJS = new autoComplete({
                    data: {
                        src: async () => {
                            try {
                                // Loading placeholder text
                                document
                                    .getElementById("autoComplete")
                                    .setAttribute("placeholder", "Loading...");
                                // Fetch External Data Source
                                const source = await fetch("https://us-central1-fir-training-c0b22.cloudfunctions.net/endpoint/locations");
                                const data = await source.json();
                                // Post Loading placeholder text
                                document
                                    .getElementById("autoComplete")
                                    .setAttribute("placeholder", me.autoCompleteJS.placeHolder);
                                document.getElementById("autoComplete").classList.remove("hidden-chatInput")
                                document.getElementById("autoComplete").classList.add("open-autoComplete")
                                document.querySelector(".chatInputBox").classList.add("hidden-chatInput")

                                // Returns Fetched data
                                return data.data;
                            } catch (error) {
                                return error;
                            }
                        },
                        keys: ["name", "type", "detail", "code", "path"],
                        cache: true,
                        filter: (list) => {
                            // Filter duplicates
                            // incase of multiple data keys usage
                            console.log(list)
                            const filteredResults = Array.from(
                                new Set(list.map((value) => value.match))
                            ).map((food) => {
                                return list.find((value) => value.match === food);
                            });
        
                            return filteredResults;
                        }
                    },
                    placeHolder: "Search for Locations...",
                    resultsList: {
                        element: (list, data) => {
                            const info = document.createElement("p");
                            if (data.results.length > 0) {
                                info.innerHTML = `Displaying <strong>${data.results.length}</strong> out of <strong>${data.matches.length}</strong> results`;
                            } else {
                                info.innerHTML = `Found <strong>${data.matches.length}</strong> matching results for <strong>"${data.query}"</strong>`;
                            }
                            list.prepend(info);
                        },
                        noResults: true,
                        maxResults: 15,
                        tabSelect: true
                    },
                    resultItem: {
                        element: (item, data) => {
                            // Modify Results Item Style
                            item.style = "display: flex; justify-content: space-between;";
                            // Modify Results Item Content
                            item.innerHTML = `
                            <span style="text-overflow: ellipsis; white-space: nowrap; overflow: hidden;">
                                ${data.match}
                            </span>`;
                        },
                    },
                    events: {
                        input: {
                            focus: () => {
                                if (me.autoCompleteJS.input.value.length) me.autoCompleteJS.start();
                            }
                        }
                    }
                });
            }
```
* In Function searchLocation need call api to get data
```
 const source = await fetch("https://us-central1-fir-training-c0b22.cloudfunctions.net/endpoint/locations");
 const data = await source.json();
```
* handle autoComplete message on **chatWindow.prototype.renderMessage** and start autoComplete if ```msgData.message[0].component.payload.template_type == "searchLocation_template"```
```
else if (msgData.message[0] && msgData.message[0].component && msgData.message[0].component.payload && msgData.message[0].component.payload.template_type == "searchLocation_template") {
  if (!msgData.fromHistory) {
      me.searchLocation()
   }
}
```
# 3. In Kore ai platform
* Print advanced message to start autocomplete:
```
var message = {
    "type": "template",
    "payload": {
        "text": "what address do you want to find ?.",
        "template_type": "searchLocation_template",
    }
};
print(JSON.stringify(message));
```
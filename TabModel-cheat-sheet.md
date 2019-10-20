# TabModel cheat sheet
example: https://cs.chromium.org/chromium/src/chrome/browser/browsing_data/navigation_entry_remover.cc?l=115

||Desktop|Android|
|--|--|--|
|window list|[BrowserList](https://cs.chromium.org/chromium/src/chrome/browser/ui/browser_list.h)|[TabModelList](https://cs.chromium.org/chromium/src/chrome/browser/ui/android/tab_model/tab_model_list.h)|
|window list<br>observer|[BrowserListObserver](https://cs.chromium.org/chromium/src/chrome/browser/ui/browser_list_observer.h)|[TabModelListObserver](https://cs.chromium.org/chromium/src/chrome/browser/ui/android/tab_model/tab_model_list_observer.h)|
|window|[Browser](https://cs.chromium.org/chromium/src/chrome/browser/ui/browser.h)->[tab_strip_model()](https://cs.chromium.org/chromium/src/chrome/browser/ui/tabs/tab_strip_model.h)|[TabModel](https://cs.chromium.org/chromium/src/chrome/browser/ui/android/tab_model/tab_model.h)|
|window<br>observer|[TabStripModelObserver](https://cs.chromium.org/chromium/src/chrome/browser/ui/tabs/tab_strip_model_observer.h)|[TabModelObserver](https://cs.chromium.org/chromium/src/chrome/browser/ui/android/tab_model/tab_model_observer.h)|
|window type|Browser->is_type_*()|(na)|
|[ui::BaseWindow](https://cs.chromium.org/chromium/src/ui/base/base_window.h)|Browser->window()|(na)|
|tab count|TabStripModel->count()|TabModel->GetTabCount()|
|[WebContents](https://cs.chromium.org/chromium/src/content/public/browser/web_contents.h)|TabStripModel->GetWebContentsAt()|TabModel->GetWebContentsAt()|
|get index of<br>WebContents|TabStripModel->GetIndexOfWebContents()|(na, need from scratch)|
|get opener|TabStripModel->(GetOpenerOfWebContentsAt)|(na, need from scratch)|
|find window by<br>WebContents|[FindBrowserWithWebContents()](https://cs.chromium.org/chromium/src/chrome/browser/ui/browser_finder.h?l=59)|[TabModelList::GetTabModelForWebContents()](https://cs.chromium.org/chromium/src/chrome/browser/ui/android/tab_model/tab_model_list.h?l=40)|
|[SessionID](https://cs.chromium.org/chromium/src/components/sessions/core/session_id.h)|Browser->session_id()|TabModel->GetSessionId()|
|[Profile](https://cs.chromium.org/chromium/src/chrome/browser/profiles/profile.h)|Browser->profile()<br>TabStripModel->profile()|TabModel->GetProfile()|
|find window by<br>Profile|[FindBrowserWithProfile()](https://cs.chromium.org/chromium/src/chrome/browser/ui/browser_finder.h?l=45)|(na, need from scratch)|
|IsOffTheRecord()|Profile->IsOffTheRecord()|Profile->IsOffTheRecord()<br>TabModel->IsOffTheRecord()|

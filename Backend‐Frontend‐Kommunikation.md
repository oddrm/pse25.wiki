im backend sind alle nötigen Änderungen schon implementiert, wenn bereits bestehender Branch => von main mergen

im frontend grundsätzlich mit useFetch über "/backend" aufrufen. Beispiel:
```
<p>query: {{ query }}, error: {{ error }}, status: {{ status }}, health: {{ health.data }}, health-error: {{
        health.error }}, health-status: {{
          health.status }}</p>
...
const health = await useFetch("/backend/health");
console.log("Requesting /backend/health");
const { data: query, error, status } = await useFetch("/backend/entries", {
  method: "GET",
  query: {
    search_string: "test",
    sort_by: "created_at",
    ascending: "false",
    page: "1",
    page_size: "20"
  }
})
```

das entspricht im Backend
```
#[get("/entries?<search_string>&<sort_by>&<ascending>&<page>&<page_size>")]
pub async fn get_entries(
    state: &State<AppState>,
    search_string: Option<String>,
    sort_by: Option<String>,
    ascending: Option<bool>,
    page: Option<u32>,
    page_size: Option<u32>,
) -> Result<Json<Vec<(EntryID, Metadata)>>, Error> {
    let sm = &state.storage_manager;
    let txid: TxID = 0;

    let entries = sm
        .get_entries(search_string, sort_by, ascending, page, page_size, txid)
        .await?;

    Ok(Json(entries))
}
```
=> dieses Beispiel ist in index.vue mit "./run.sh dev" und "./run.sh prod" getestet

speziell dieser Pfad gibt momentan im storagemanager noch mock data zurück, die Backend API ist auch noch nicht ganz fertig (es kommt wahrscheinlich noch was mit txid dazu)
manche queries brauchen POST oder PUT Anfragen anstatt GET, die funktionieren jetzt vermutlich noch nicht wegen fehlenden CORS Headern (kümmere ich mich noch drum)

[useFetch Dokumentation](https://nuxt.com/docs/4.x/api/composables/use-fetch)
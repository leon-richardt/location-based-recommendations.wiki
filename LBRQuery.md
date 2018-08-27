Eine LBRQuery überträgt die ClientConfiguration der App an den LBRServer. Dessen Antwort beinhaltet eine Collection passender ScoredEvents. Eine LBRQuery kann folgendermaßen genutzt werden:
`
LBRQuery lbrQuery = new LBRQuery(clientConfiguration);
// blocking until result returns or timeout
QueryResultSummary<ScoredEvent> resultSummary = lbrQuery.run();
if( resultSummary.getResultState() == QueryResultState.OK ) {
// use foreach loop on resultSummary or user resultSummary.getAll() to process received data
}
`
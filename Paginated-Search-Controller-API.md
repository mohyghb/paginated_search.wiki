```dart

enum Type {
   // Search has been successful and data is available
   data,
   // Initial search loading
   loading,
   // Initial search error
   error,
   // When we are loading the next batch of items (not the initial batch)
   onGoingLoading,
   // When we get an error while getting the next batch of items (not the initial batch)
   onGoingError,
}

class PaginationState<T> {
   // which page of search we are on, the first page is denoted as 0
   final int page;
   // which type of state are we on: data, loading, error, onGoingLoading, onGoingError
   final Type type;
   // When the search provider doesn't have anymore items to provide based on the query
   final boolean hasNoMoreItems;
   // Search items
   final List<T> items;
   
   // only applicable if the type is [error] or [onGoingError]
   final Object? error;
   final StackTrace? stackTrace;
}


// Searches items and provides them to PaginatedSearchController
abstract class SearchProvider<T> {
    /// perform a search, you can get the respective inputs of the search using [ref]
    /// e.g. filter, search text, etc... and customize the query based on the pagination [state]
    Future<List<T>> performSearch(Ref ref, PaginationState state);
}

class PaginatedSearchController<T, Q> extends Notifier<T> {
   
   // The function that is called to generate a search
   final SearchProvider searchProvider;
   
   void search(Q query);

   
}

```
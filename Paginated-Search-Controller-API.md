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
   
   // The amount of time between debouncing a search. Useful for when having a search as you type feature
   // so that you don't send multiple queries to your backend for each individual keystrokes 
   final Duration debounceDuration;
   
   // True if the initial batch should be loaded when the view is opened
   // False if no search items should be available on initial load
   final boolean loadInitialBatch;
   
   
   // The function to be called for the initial search, whether it automatically gets called as user types
   // or when they hit the search button
   void search();

   // Resets the state of the pagination search and searches the initial page again
   void refresh();

   // Resets the state of the pagination search without searching the initial page again
   void clear();
   
}
```